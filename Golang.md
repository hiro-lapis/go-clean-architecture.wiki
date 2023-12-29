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
