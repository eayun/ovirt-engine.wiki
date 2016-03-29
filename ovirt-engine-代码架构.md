#### maven 结构：
* bll(business logic layer)
  * 包含 ```***Command``` 类
* dal(database access layer)
* vdsbroker(vdsm broker(manager))
  * 包含 ```***VDSCommand``` 类
* common
  * 常见得基本类（如 ```VM```、 ```VDS``` 类）
  * 传给 command 得参数定义（```***Parameter``` 类）

#### Command 的执行过程：
* 前端准备 Command 请求：
  * 构建参数（构建 ```***Parameter``` 类）
  * 确定 Command 类型（```VdcActionType``` 类）
* 前端发送 Command 请求：
  * Frontend.getInstance().runAction/runQuery()
* 后端接收 Command 请求
  * Backend 通过 ``VdcActionType``` 参数找到对应 Command 类型，然后执行 Command 类型的 executeCommand()

#### bll 与 dal 的交互：
* getXXXDao().save/update/delete(entity)

#### dal 的实现：
* XXXDao（把一个数据库表对应到一个 java 类，并封装增删改查的操作）
* XXXDaoImpl（定义 RowMapper， CRUD 的实现（调用 postgresql 存储过程））

#### bll 与 vdsbroker 的交互：
* Command 构建参数（构建 ```***Parameter``` 类）
* Command 确定 VDSCommand 类型（```VDSCommandType``` 类）
* bll 或 vdsbroker 通过 getBackend().getResourceManager().RunAsyncVdsCommand()/resourceManager.runVdsCommand() 来调用 VDSCommand

#### vdsbroker 与 vdsm 的交互
* VDSCommand 通过 getBroker().XXX() 来调用 vdsm 的 api

#### command 调用规则：
* 前端可以调 bll
* bll 可以调 bll
* bll 可以调 vdsbroker
* vdsbroker 可以调 vdsbroker

#### 示例：一个 COmmand 得执行过程（AddVmCommand）

VmBaseListModel.saveNewVm() -> Frontend.getInstance().runAction() -> Backend.runAction() -> AddVmCommand.executeCommand() -> 

