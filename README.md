# 跨门店兼岗人员的授权隔离与复核接棒

`lab/` 提供本地资料接口，`data/` 保存各来源的合成记录。运行使用 Linux 和 Node.js 22。资料不含真实客户账户或联系方式。服务器只监听回环地址，默认端口为 4190，可通过 `PORT` 修改。设置 `LAB_PORT` 时优先使用它。`GET /health` 检查资料服务是否已就绪。

```sh
npm ci --ignore-scripts --no-audit --no-fund
npm test
npm start
```

`npm test` 核对资料接口、合成签名以及适用的身份提供方交互。`GET /sources` 查询可用资料源。`GET /sources/{id}/key` 返回该次服务实例的公开 JWK，`GET /sources/{id}/records` 返回全部登记记录，附加记录编号可查询单条。编号的作用范围是资料源。响应是以数组封装的签认数据，`payload` 是含 `issuer` 的原始 JSON 的 Base64URL 编码，`signature` 是对 `payload` 的 ASCII 字节作的 Ed25519 签名。资料服务不接受写入。给出的时刻使用 UTC，时刻字段按各自来源解释。资料服务重启会更新演练密钥。

## 资料来源

- `head-office`。总部职工身份与跨店别名。`person` 为稳定人员号，`login` 为各柜面身份。`authorization` 指总部只能安排案件指定角色。
- `meridian`。门店的岗位和班次，区间起始包含，结束不含。`corrects` 引用受影响班次，`invalidFrom` 是修正后班次不再成立的时刻。正常下班无需更正单。
- `larch`。另一门店的班次和借调。`loan` 适用指定门店和角色，同一员工在原门店的其他权限没有被借出。
- `records`。联络更正资料与资料端回报。使用 `case`、`revision` 辨认材料版本，`appliedAt` 属资料端。
- `counter`。两家门店柜面记录。`revision` 是经办及复核当地签过的材料版本。出现晚到的班次纠正时柜面历史事实仍可查。
