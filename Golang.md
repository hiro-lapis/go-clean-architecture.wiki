## struct

### marshal unmarshal

marshal => JSONをstructに変換する処理
unmarshal => structをJSONに変換する処理

## struct の定義について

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