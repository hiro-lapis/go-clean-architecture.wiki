## cli

### go mod init
プロジェクトを新規作成する時は、プロジェクトのroot path内で `go mod init`  
npm init, git initと同等のプロジェクト作成時の初期処理コマンド

### go mod tidy 

`.go`ファイル中で外部パッケージを使用するコードを書いた後は、`go mod tidy`
コード中のimport文を元に依存関係の解決を行なってくれる。
＊コマンドを打つ場所はプロジェクトrootで。外部パッケージを使用するコードのあるディレクトリまで行く必要はない
＊dockerを使っている時はdockerコンテナ内で実行すること


## struct

### marshal unmarshal

marshal => JSONをstructに変換する処理
unmarshal => structをJSONに変換する処理

### struct の定義について

struct に `json:` を定義することで、structをJSONにunmarshalするときに、json:に定義したkeyに変換してくれる

```
type User struct {
	ID        uint      `json:"id" gorm:"primaryKey"`
	Email     string    `json:"email" gorm:"unique"`
	Password  string    `json:"password"`
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}
```

[commit](https://github.com/hiro-lapis/go-clean-architecture/pull/1/commits/cd31c4ab45f71b6bd6b213f1ed494b7a46b13dae)


- structのメソッドとして定義したい関数は、関数名の前にstructのレシーバを書く ref:[A tour of Go](https://go.dev/tour/methods/2)
- structのメソッドは、structを定義しているのと同じpackageの中でのみ定義可能 ref:[Methods continued](https://go.dev/tour/methods/3)

```.go
type Vertex struct {
	X, Y float64
}

// 1. define as a regular func
func Abs(v Vertex) float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

// 2. define struct as receiver func
func (v Vertex) Abs() float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func main() {
	v := Vertex{3, 4}
	fmt.Println(Abs(v))
	fmt.Println(v.Abs())
}
```

- レシーバ引数にはvalue type, pointer typeがある。レシーバにとったinstance自体の値を変更したい時はpointer receiverを使う。それに限らず、pointerを渡す方がgolangの作法として一般的である[Pointer receivers](https://go.dev/tour/methods/4)

```.go
type Vertex struct {
	X, Y float64
}

func (v Vertex) Abs() float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func (v *Vertex) Scale(f float64) {
	v.X = v.X * f
	v.Y = v.Y * f
}

```

## gorm

### migration

gormはstructの定義を元にマイグレーションを作成することができる。

1. 後述`struct 定義との連携`の要領でstructに型定義、カラム名を定義
2. gormのDBインスタンスの[`AutoMigrate`](https://pkg.go.dev/gorm.io/gorm@v1.25.5#DB.AutoMigrate)関数にマイグレーションさせたいmodelを渡す

```
func main() {
	dbConn := db.NewDB()
	defer fmt.Println("Successfully connection")
	defer db.CloseDB(dbConn)
	// pass models that you want to migrate
	dbConn.AutoMigrate(&model.User{}, &model.Task{})
}
```

### struct 定義との連携

structを定義する際、`gorm:`を使ってDDL上の制約も設定することができる。
``や""を使った書き方に少しクセがあるので、エディタの補完がない時は書き方に注意すること

```
type User struct {
	ID        uint      `json:"id" gorm:"primaryKey"` // プライマリキー(リレーションの取得などで)として扱う
	Email     string    `json:"email" gorm:"unique"`   // ユニーク制約
}


type Tast struct {
	ID          uint      `json:"id" gorm:"primaryKey"`
	Title       string    `json:"title"`
	Description string    `json:"description"`
	CreatedAt   time.Time `json:"created_at"`
	UpdatedAt   time.Time `json:"updated_at"`
        User        User      `json:"user" gorm:"foreignKey:UserID; contstraint:OnDelete:CASCADE"` // リレーションの取得に別フィールド(UserID)を使う。外部Model削除でTaskも削除
	UserID      uint      `json:"user_id" gorm:"not null"` // データ作成時にnot null
}

```

### ORMメソッドの実装

ref: [implement get user by email](https://github.com/hiro-lapis/go-clean-architecture/pull/3/commits/7b8aaa20d8e0611d72ebcf1bb27ea91330a7ef1e)

戻り値を格納する変数を関数に渡して値を入れる作法はORMメソッドでも同様。

```.go
func (ur *userRepository) GetUserByEmail(user *model.User, email string) error {
	if err := ur.db.Where("email=?", email).First(user).Error; err != nil {
		return err
	}
	return nil
}
```

上記メソッドは`user`というポインタ引数をとる。処理に必要なのではなく、DBから取得した値を格納する。
`user`ポインタの引数にDBから取得した値を入れ、returnする必要はないため、returnする値はerrorのみ。

### INSERT

```.go
func (ur *userRepository) CreateUser(user *model.User) error {
	if err := ur.db.Create(user).Error; err != nil {
		return err
	}
	return nil
}
```

`db.Create()`にmodelの**ポインタ**を引数で渡してやると、テーブル指定などを特に意識することなくINSERTすることができる。
INSERTで作成されたデータの値は、自動的に引数に上書きされる。

### Clauses

Clause = 句(文章における単語の切れ目)のこと
クエリの詳細な設定をしたい時には[`Cluases`](https://gorm.io/docs/sql_builder.html#Clauses)を使う。

#### Locking

指定した種類でテーブルor行をロック

```.go
Clauses(clause.Locking{Strength: "UPDATE"}). // -> 専有ロックの取得

```

#### onConflict(upsert)

指定した条件で検索し、既存のデータがなければINSERT,あればUPDATEを行う
更新の際は、DoUpdatesに記載のカラムだけが更新対象になる

```.go
db.Clauses(clause.OnConflict{
    Columns: []clause.Column{{Name: "id"}}, // 衝突を検出するカラムを指定
    DoUpdates: clause.Assignments(map[string]interface{}{
        "name":       task.Name,      // 衝突時に更新するカラムと値
        "order":      task.Order,     // 衝突時に更新するカラムと値
        "is_active":  task.IsActive,  // 衝突時に更新するカラムと値
    }),
}).Create(&task) // レコードの挿入（または更新）
```


## ポインタ

### 関数定義(ポインタを引数定義する)

```.go
func (v *Vertex) Scale(f float64) {
	v.X = v.X * f
	v.Y = v.Y * f
}
```

上記の`*Vertext`にすることで値そのものでなく、引数にとった変数を格納するポインタを引数にとることができる。
`*`は関数定義以外のコードでは使わない。

関数処理内では、`v.X`のようにすることで、そのまま引数の値を参照できる
関数処理内で、引数のポインタを参照したい時は`&v`で参照
関数処理内で引数に与えた変更は、関数呼び出しもとの変数にも影響を与える

[Pointer receivers](https://go.dev/tour/methods/4)

gormの箇所でも分かるように、golangでは参照(ポインタ)渡しを多用する。
外部packageでもポインタを用いた実装がされているため、自身で実装する箇所を値渡しにすると外部packageとで作法が異なる歪な実装になってしまうので注意

#### 関数実行(ポインタを渡す)

参照渡し(変数のポインタを渡す)場合は`&`を使う


```.go
func ScaleFunc(v *Vertex, f float64) {
	v.X = v.X * f
	v.Y = v.Y * f
}
var v Vertex
ScaleFunc(v, 5)  // Compile error!
ScaleFunc(&v, 5) // OK
```

#### ポインタレシーバメソッドの実行

structのメソッドとして定義されたポインタレシーバメソッドは、変数にstructの値、structのポインタどちらが入っていても実行できる。

[Methods and pointer indirection](https://go.dev/tour/methods/6)
のコードを見ると、`v`は値, `p`はポインタが入っている変数だが、どちらもエラーなくメソッド実行できている。

また、structのメソッド定義の際に値渡しの関数としてメソッド定義しても、golangが内部的にポインタレシーバ関数として解釈して関数実行できるようにしてくれている
[Methods and pointer indirection (2)](https://go.dev/tour/methods/7)で`Abs()`は値渡し関数として定義されているが、メソッド実行は問題なくできている。



#### ポインタ値の参照

ポインタ引数をそのまま参照すると、ポインタのアドレスが表示される





### 環境変数 

`os.Getenv`を普通に使うと、実行環境自体の環境変数を参照して表示する。.envがプロジェクト内にあってもそれを参照することはない。
コンテナを使ってない場合、端末自体の環境変数を参照する。

```
```

ただし、godotenvを使うと`.env`を参照して環境変数を読み込める。

```.go
// BAD
func NewDB() *gorm.DB {
        // いきなりos.Getenvすると端末自体のグローバルな環境変数を読み込む
        // 端末にGO_ENV=devを設定しないと後続の処理が落ちる
	if os.Getenv("GO_ENV") == "dev" {
		err := godotenv.Load()
		if err != nil {
			log.Fatalln(err)
		}
	}
	url := fmt.Sprintf("postgres://%s:%s@%s:%s/%s",
		os.Getenv("POSTGRES_USER"),
		os.Getenv("POSTGRES_PW"),
		os.Getenv("POSTGRES_HOST"),
		os.Getenv("POSTGRES_PORT"),
		os.Getenv("POSTGRES_DB"),
	)
	return db
}
// GOOD
func NewDB() *gorm.DB {
	err := godotenv.Load() // 最初に.envを使った読み込みをする
	if err != nil {
		log.Fatalln(err)
	}
        // .envが参照できているので成功する!
	url := fmt.Sprintf("postgres://%s:%s@%s:%s/%s",
		os.Getenv("POSTGRES_USER"),
		os.Getenv("POSTGRES_PW"),
		os.Getenv("POSTGRES_HOST"),
		os.Getenv("POSTGRES_PORT"),
		os.Getenv("POSTGRES_DB"),
	)
	return db
}
```

### interface 

golangにおいて、interfaceは関数のグルーピング
実装するstruct自体がinterfaceを実装する必要はなく、変数にinterfaceで型づけをして、変数にそれを実装するstruct instanceを入れることで実装を強制することができる ref:[Interfaces](https://go.dev/tour/methods/9)


```
package main

import (
	"fmt"
	"math"
)

type Abser interface {
	Abs() float64
}

func main() {
	var a Abser
	f := MyFloat(-math.Sqrt2)
	v := Vertex{3, 4}

	a = f  // a MyFloat implements Abser
	a = &v // a *Vertex implements Abser

	// In the following line, v is a Vertex (not *Vertex)
	// and does NOT implement Abser.
	a = v
        // こっちだとエラー発生しない
	a = &v

	fmt.Println(a.Abs())
}

type MyFloat float64

func (f MyFloat) Abs() float64 {
	if f < 0 {
		return float64(-f)
	}
	return float64(f)
}

type Vertex struct {
	X, Y float64
}

func (v *Vertex) Abs() float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}
```

### interface実装の一連の流れ

ref:[commit](https://github.com/hiro-lapis/go-clean-architecture/pull/3/commits/7db5ee34b515e1df49dd59c8beb28826f583868b)

1.interfaceに定義
golangにおいて、interfaceは関数のまとまり。
ドメインでまとめた関数をinterfaceに定義する

```.go
type IUserRepository interface {
	GetUserByEmail(user *model.User, email string) error
	CreateUser(user *model.User) error
}
```


2.実装するstruct(実クラス)を定義

```.go
type userRepository struct {
	db *gorm.DB
}
```

実装するstructを定義。
interfaceは関数を定義するのに留まるのに対し、実装するstructはプロポティを持つ
実装に依存する要素structに定義することで、interfaceをどのように実現するのかを実装structごとに定義できる。
なお、実装

3. constructorを定義

引数：実クラスのインスタンス化するのに必要な値
戻り値：interface
で関数定義する

```.go
func NewUserRepository(db *gorm.DB) IUserRepository {
	return &userRepository(db)
}
```

ここまでのコードをまとめると、以下のようになる。

```.go

// ユーザ関連の処理で必要になるであろうCRUD処理の関数
type IUserRepository interface {
	GetUserByEmail(user *model.User, email string) error
	CreateUser(user *model.User) error
}

// 実クラスを定義。interfaceで未定義の実処理に必要となる依存を定義
// userRepository is a struct that implements the IUserRepository interface.
type userRepository struct {
	db *gorm.DB
}

// 実処理に必要となる依存を引数にとり、実クラスをインスタンス化。戻り値の型をinterfaceとして返してあげることで、呼び出し側と実クラスの実装を依存しないようにできる
// constructor
func NewUserRepository(db *gorm.DB) IUserRepository {
	return &userRepository(db)
}
```

・実装するstruct(実クラス)の関数を定義

```.go

```