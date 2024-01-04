### Laravelとの比較

#### 関数定義

Golangでは取得系の関数であっても戻り値の定義がされないことが多くなる

```.go
// go
type ITaskRepository struct {
  GetTaskById(task *model.Task, userId uint, taskId uint) error
}
```

```.php
// php
interface StepRepositoryInterface
{
    public function findShowData(int $step_id): Step;
}
```

phpのコードでは、引数に取得に必要な値をとり、関数の戻り値で取得する情報の型が定義されている。
golangでは第一引数の`task`のポインタを渡し、引数の値を書き換えることで情報取得する。第二、第三引数が取得に必要な値となる

取得する情報の受け皿となる変数、取得に必要な情報の変数、両方が引数として混在してて紛らわしくない？って感じが最初はするけど、
取得する情報の受け皿となる変数はポインタを渡され、単に取得に必要な情報は値渡しされる、という使い分けで区別することができる

#### ORMの作法

```.go
type Task struct {
	ID          uint      `json:"id" gorm:"primaryKey"`
	Title       string    `json:"title"`
	Description string    `json:"description"`
	CreatedAt   time.Time `json:"created_at"`
	UpdatedAt   time.Time `json:"updated_at"`
	User        User      `json:"user" gorm:"foreignKey:UserID; contstraint:OnDelete:CASCADE"`
	UserID      uint      `json:"user_id" gorm:"not null"`
}

func (tr *taskRepository) GetAllTasks(tasks *[]model.Task, userId uint) error {
	if err := tr.db.Joins("User").Where("user_id = ?", userId).Order("created_at").Find(tasks).Error; err != nil {
		return err
	}
	return nil
}
```

・全件取得は`Find`。`Get`ではない
・golangはテーブル指定しなくても、`Find(tasks)`で`tasks`の型から自動的に参照するテーブルを決めてくれる
・modelへのback quote hintingでJOINに使うカラムを設定。クエリでJOINする時は`Joins`でOK
・Joinsを使うとINNER JOINされる

```.go
func (tr *taskRepository) GetTaskById(task *model.Task, userId uint, taskId uint) error {
	// 書き方のバリエーション
	// pattern1 Firstの引数条件を渡す
	if err := tr.db.Where("user_id = ?)", userId).First(task, taskId).Error; err != nil {
		return err
	}
	// pattern2 条件の数だけWhereを書く
	// if err := tr.db.Where("user_id = ?)", userId).Where("id = ?", taskId).First(task).Error; err != nil {
	// 	return err
	// }
	// pattern3 Whereは1つで条件を複数渡す
	// if err := tr.db.Where("user_id = ? AND id = ?", userId, taskId).First(task).Error; err != nil {
	// 	return err
	// }
	return nil
}
```

・WhereはLaravelより使い方が柔軟

## レスポンス用構造体の必要性

golangでポインタ渡しを多用することにより、引数にとったmodelの値がそのまま後続の処理で書き換えられることが頻繁に起こる。
これにより、入力値として受け取った値とは別でレスポンス用の構造体を作成し、そちらに返却する値を返す実装が多くなる。

```.go
func (tu *taskUsecase) CreateTask(task model.Task) (model.TaskResponse, error) {
        // CreateTask(task *model.Task) error というポインタ渡しでのCreate処理
	if err := tu.tr.CreateTask(&task); err != nil {
		return model.TaskResponse{}, err
	}
	response := model.TaskResponse{
		ID:          task.ID,
		Title:       task.Title,
		Description: task.Description,
		CreatedAt:   task.CreatedAt,
		UpdatedAt:   task.UpdatedAt,
	}
	return response, nil
}

```