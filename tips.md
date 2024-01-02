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


