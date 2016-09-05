## 结构

![AuthenticationService](http://yuml.me/diagram/nofunky;dir:LR/class/[AuthenticationService]^-[MultipleTypeAuthenticationService], [MultipleTypeAuthenticationService]uses-.->[AuthenticationSpi], [AuthenticationSpi]^-[PasswordAuthentication], [AuthenticationSpi]^-[TokenAuthentication].svg)

有多种类型的 Authentication 实现，如密码认证、Token 令牌认证。

MultipleTypeAuthenticationService 实现 AuthenticationService，它负责和认证类型无关的任务。

和认证类型相关的任务，则由相应类型的 AuthenticationSpi 负责。

MultipleTypeAuthenticationService 可以通过与 ServiceRegister 类似的 AuthenticationServiceRegister 与 AuthenticationSpi 实现通信。

## 例子
修改 Certificate 涉及 ① 验证（发送请求者）有修改权限 ② 执行修改 Certificate 操作。

MultipleTypeAuthenticationService 负责完成其中的 ①。

② 则由不同类型的 AuthenticationSpi 完成。如 Password 类型的 Certificate 由 PasswordAuthentication 负责完成 ②，Token 类型的 Certificate 由 TokenAuthentication 负责完成 ②。