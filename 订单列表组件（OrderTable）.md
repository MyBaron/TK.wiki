## 订单列表组件
### 功能
* 查询订单以表格形式展示
* 支持分页
* 支持传入日期和类型查询
  * type=0 按天查
  * type=1 按月查
  * type=2 按年查


### 使用

* 引入``import orderTable from "@/components/OrderTable.vue";``
* 使用``<order-table :quaryCondition="quaryCondition"></order-table>``
* ``quaryCondition``对象,默认值type=0
``` js
quaryCondition={
    data  //日期 非必须
    type  //查询类型
}
```