### 协议

## 数据包格式

一个数据包包括 `包头` 、`数据段` 、 `CRC校验码` 组成
```
Head_ = DataHead
byData_ = [0x00000000,0x00000000]
check_ = 0x0000

SerialPackage = [Head_, byData_, check_] 
```

#### 包头
由`模块ID`、 `数据ID`、 `数据长度`、 `接收长度`组成,共6个字节;
```
# moduleId + dataId + dataLen + recvLen
DataHead = [MODULEID, 0x0000, 0x00, 0x00]
```
####

