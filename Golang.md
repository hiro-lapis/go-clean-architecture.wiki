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

### gorm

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