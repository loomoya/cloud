# Loomoya Cloud

[English](./README.md) | **中文**

> 一个 API Key，访问多个模型，预充值额度。

`cloud.loomoya.com` 的公开支持入口。这个仓库用于登记云端服务的问题、账号与计费相关咨询，
以及对外说明服务边界。云端源码不开源。

## 服务内容

- **统一网关**：OpenAI 兼容接口，一个 Key 调用多个模型
- **预付费额度**：按实际 token 用量结算，用多少扣多少，不订阅、不自动续费
- **用量可见**：调用记录、模型、token 数与费用可在控制台查看

## 价格

定价与额度包见 https://cloud.loomoya.com/#packs （当前为 US$20 与 US$60 两档）。
价格以页面显示为准；页面会标注每档到账额度与赠送说明。

## 退款

未使用的额度可在购买后 24 小时内申请全额退款；超过 24 小时或额度已被部分使用不予退款。
因服务故障导致额度无法使用的，经核实后全额退款。完整条款见
https://cloud.loomoya.com/terms#refunds 。

## 相关链接

| | |
| --- | --- |
| 控制台 | https://cloud.loomoya.com |
| 服务条款 | https://cloud.loomoya.com/terms |
| 隐私政策 | https://cloud.loomoya.com/privacy |
| CLI | https://github.com/loomoya/cli |

## 反馈

- 账号、额度、支付、API Key 问题：在本仓库开 Issue
- 安全问题：**不要开公开 Issue**，见 [SECURITY.md](./SECURITY.md)

提交 Issue 时请不要贴 API Key、完整邮箱或订单号，提供后四位或打码截图即可。
