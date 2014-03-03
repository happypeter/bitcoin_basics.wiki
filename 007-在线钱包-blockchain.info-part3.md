- 本集讨论 blkchn 的安全性问题，先说优势，再说说不足以及解决方案

- blcchn 并没有在服务器上存储我们的 prvkey，存的是加密的。
  - 在 `import/export` 标签下面可以看到加密的 private key，服务器上存的就是这个
  - 但是也可以 `export unencrypted` 可见必须要用你自己的账号登陆之后才能看到，一切都发生在你自己的笔记本上面
 
- 安全
  - 注册之后要开启 google authenticator
    - account settings -> passwords
  - 二级密码（转账密码）需要设置
    - account settings -> passwords

- 很多人都在用这个，所以如果有系统漏洞会被及时的发现的： https://blockchain.info/charts/my-wallet-n-users

- 在线钱包只是个钱包，你不会一次把一万块钱放进自己的钱包吧
  - 在线应用虽然有他天然的脆弱性，但是比起我们满是 autorun 的 windows
  机器上安装客户端钱包比起来，可能安全性更高
    - 而且使用客户端，很多人不懂得如何去备份钱包文件，容易自己把文件弄丢，而
    blockchain.info 这里会有相应地备份策略的
    - 建议不要安装手机 app，因为手机可能会丢
      - 给大家分析一下手机 app 的利和弊
  - 在另外的视频里，我会介绍纸钱包
