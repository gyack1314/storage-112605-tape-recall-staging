# 磁带回读服务的装载调度与暂存交付

磁带驱动器与暂存区均为本地模拟资源。样本以 UTF-8 文本模拟字节，checksum 是十六进制 SHA-256。通过 drive/generation 为每次装载命名，position 表示带上顺序位置。

## 输入消息

每个 JSONL 文件是一段独立输入记录。每行包括整数秒点 at、消息名称 kind 与对象 record。at 代表中间件收到消息的时刻，同一秒内按行序提交。业务时间和对应回执引用写在 record 中。

- **setup**　drives 列出驱动器；cache 为暂存字节数，bypass 为同带调度能绕过更早异带请求的上限。
- **catalog**　登记 object/rev、tape、position、bytes、checksum。
- **recall**　reader 请求 object/rev，urgent 可表示紧急；expires_at 为最长领取等待的秒点，可缺省。
- **cancel**　取消 reader 的等待。
- **mounted**　drive/tape/generation 的装载成功或失败。
- **data**　drive/generation、object/rev 的结果，包含 text 与设备报告的 bytes 和 checksum。
- **unmounted**　drive/generation 确认解除这次装载。
- **claim**　由 reader 领取并固定副本；可用期限由请求 expires_at 提供。
- **release**　释放 reader 所领副本。
- **tick**　调度器尝试安排设备或空间。
- **restart**　服务重启。
- **inspect**　查询状态。

## 示例

- one-read-two-claimants.jsonl
- corrupt-read-cannot-monopolize.jsonl

## 读取演练资料

运行环境为 Python 3.11，只使用标准库。在根目录运行以下命令可核对文件格式及读取接口。

    python3 scenario_reader.py examples
    python3 -m unittest discover -v

资料读取器会按文件统计各类参与方消息的数量。演练记录只描述各参与方交给系统的输入。
