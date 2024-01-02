## routing

## コンテキスト

```.go
e.GET("/users/:id", func(c echo.Context) error {
    // パスからIDを取得
    id := c.Param("id")
    // クエリパラメータを取得
    name := c.QueryParam("name")
    // 応答を送信
    return c.JSON(http.StatusOK, map[string]string{"id": id, "name": name})
})
```

HTTPリクエストとレスポンスのライフサイクル全体にわたるデータと機能のセットをカプセル化するオブジェクト
サーバ処理の初期においては、リクエストのbodyなどユーザの入力値を参照する

サーバ処理後半においては、レスんポンスで返す情報の処理を行う

## [リクエストバインディング](https://echo.labstack.com/docs/quick-start#handling-request)

structがjson定義されている場合、それをrequest body内のkey/valueにバインドすることができる

```.go
type User struct {
    Name  string `json:"name" xml:"name" form:"name" query:"name"`
    Email string `json:"email" xml:"email" form:"email" query:"email"`
}

e.POST("/users", func(c echo.Context) error {
    u := new(User)
    if err := c.Bind(u); err != nil {
        return err
    }
    return c.JSON(http.StatusCreated, u)
    // or
    // return c.XML(http.StatusCreated, u)
})
```

## 