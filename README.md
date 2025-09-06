# Xos 测试网机器人

Xos 测试网自动化机器人，支持多账户操作和MySQL数据库集成。

- 注册地址：[Xos Testnet](X.ink/CLFZWK)
- 连接新钱包
- [水龙头](https://faucet.x.ink/)
- [去中心化交易所](https://dex.x.ink/swap)

## 功能特性

### 🤖 自动化功能
- 自动获取账户信息
- 自动使用 [Proxyscrape 免费代理](https://proxyscrape.com/free-proxy-list) - `选择 1`
- 自动使用私人代理 - `选择 2`
- 自动无代理运行 - `选择 3`
- 自动轮换无效代理 - `y` 或 `n`
- 自动签到领取
- 自动执行抽奖
- 自动领取水龙头 - `需要 2captcha 密钥`
- 自动包装 - 解包装
- 自动进行交换交易
- 多账户支持

### 🗄️ 数据库集成功能
- 自动保存用户积分到MySQL数据库
- 记录钱包地址、积分数量和操作类型
- 防重复插入（每天每个钱包地址只保存一条记录）
- 连接池管理，提高性能
- 优雅降级（数据库连接失败时不影响主要功能）
- 完善的错误处理机制

## 系统要求

- 确保已安装 Python 3.9 或更高版本和 pip
- 2captcha 密钥（可选）
- MySQL 数据库（可选，用于数据存储）

## 安装步骤

1. **克隆仓库：**
   ```bash
   git clone https://github.com/jessdy/XosTestnet-BOT.git
   ```
   ```bash
   cd XosTestnet-BOT
   ```

2. **安装依赖：**
   ```bash
   pip install -r requirements.txt # 或 pip3 install -r requirements.txt
   ```

### 注意：请先检查您的 web3、eth-account 和 eth-utils 库版本。如果与 requirements.txt 中的版本不同，您必须卸载该库。
- **检查库版本**
  ```bash
  pip show library_name
  ```
- **卸载库**
  ```bash
  pip uninstall library_name
  ```
- **安装指定版本的库**
  ```bash
  pip install library_name==version
  ```

## 配置说明

### 基础配置文件

- **accounts.txt：** 在项目目录中找到 `accounts.txt` 文件。确保 `accounts.txt` 包含脚本期望格式的数据。文件格式示例：
  ```
  your_private_key_1
  your_private_key_2
  ```

- **2captcha_key.txt：** 在项目目录中找到 `2captcha_key.txt` 文件。确保 `2captcha_key.txt` 包含脚本期望格式的数据。文件格式示例：
  ```
  your_2captcha_key
  ```

- **proxy.txt：** 在项目目录中找到 `proxy.txt` 文件。确保 `proxy.txt` 包含脚本期望格式的数据。文件格式示例：
  ```
  ip:port # 默认协议 HTTP
  protocol://ip:port
  protocol://user:pass@ip:port
  ```

### 数据库配置（可选）

#### 1. 数据库表结构

创建 `user_rewards` 表：
```sql
CREATE TABLE user_rewards (
    id INT AUTO_INCREMENT PRIMARY KEY,
    wallet_address VARCHAR(42) NOT NULL,
    points DECIMAL(20,8) DEFAULT 0,
    action_type VARCHAR(50) DEFAULT 'check_balance',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_wallet_address (wallet_address),
    INDEX idx_created_at (created_at)
);
```

#### 2. 数据库配置文件

编辑 `db_config.json` 文件：
```json
{
  "host": "localhost",
  "port": 3306,
  "user": "your_username",
  "password": "your_password",
  "database": "xos_testnet_bot",
  "charset": "utf8mb4"
}
```

#### 3. 数据存储格式

| 字段 | 类型 | 说明 |
|------|------|------|
| id | INT | 自增主键 |
| wallet_address | VARCHAR(42) | 钱包地址 |
| points | DECIMAL(20,8) | 积分数量 |
| action_type | VARCHAR(50) | 操作类型（如：check_balance） |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |

## 运行程序

```bash
python bot.py # 或 python3 bot.py
```

## 数据库使用说明

1. **首次使用**：
   - 创建MySQL数据库
   - 执行上述SQL创建表结构
   - 配置 `db_config.json` 文件

2. **运行程序**：
   - 程序启动时会自动加载数据库配置
   - 成功连接后会显示绿色提示信息
   - 每次获取用户积分后自动保存到数据库

3. **查看数据**：
   ```sql
   SELECT * FROM user_rewards ORDER BY created_at DESC;
   ```

## 故障排除

### 数据库连接问题
- 检查 `db_config.json` 配置是否正确
- 确认MySQL服务是否运行
- 验证用户权限是否足够

### 配置文件问题
- 程序会显示黄色警告信息（如果配置文件不存在）
- 数据库功能被禁用，但不影响主要功能

### 表不存在
- 执行上述SQL语句创建表结构
- 确认数据库名称是否正确

## 安全注意事项

1. **配置文件安全**：
   - 不要将 `db_config.json` 提交到版本控制系统
   - 使用强密码保护数据库账户

2. **网络安全**：
   - 建议使用本地数据库或安全的内网连接
   - 配置防火墙限制数据库访问

3. **数据备份**：
   - 定期备份数据库
   - 设置合适的数据保留策略

## 支持作者

- **EVM:** 0xD6611773079e022B4E403a5DF8152Cda9fA9B11f
- **SOL:** EEG8sYSWaU7S9c1NPKvkzWXZbfutvoRaR7sNtqrA22ru

感谢您访问此仓库，别忘了点赞和关注。
如果您有问题、发现问题或有改进建议，请随时联系我或在此 GitHub 仓库中开启 *issue*。

**注意**：数据库功能是可选的，即使不配置数据库，程序也能正常运行所有核心功能。