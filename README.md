# 法律法规实体页索引

生成时间: 2026-06-15 00:15  
总法律: 18 部 (14 自建 + 4 FFMRyan 原文)  
总法规: 9 个  
总计: 27 个实体页

## LAW 类型 (上位法)

- **劳动合同法** (2007) — `law/law-labor-contract.md`
- **劳动法** (1994) — `law/law-labor.md`
- **社会保险法** (2010) — `law/law-social-insurance.md`
- **工伤保险条例** (2003) — `law/law-work-injury.md`
- **劳动争议调解仲裁法** (2007) — `law/law-labor-dispute.md`
- **增值税法** (2025) — `law/law-value-added-tax.md`
- **个人所得税法** (1980) — `law/law-individual-income-tax.md`
- **企业所得税法** (2007) — `law/law-corporate-income-tax.md`
- **税收征管法** (1992) — `law/law-tax-administration.md`
- **印花税法** (2021) — `law/law-stamp-duty.md`
- **劳务派遣暂行规定** (2014) — `law/law-min-wage-regulation.md`
- **劳动合同法实施条例** (2008) — `law/law-probation.md`
- **法定节假日** (1949) — `law/law-statutory-holiday.md`
- **妇女权益保障法** (1992) — `law/law-women-protection.md`

## LAW 类型 (FFMRyan 原文 / 4 部)

- **中华人民共和国劳动法** (1994 / 2018 修正) — `law/中华人民共和国劳动法.md`
- **中华人民共和国劳动合同法** (2007 / 2012 修正) — `law/中华人民共和国劳动合同法.md`
- **中华人民共和国劳动争议调解仲裁法** (2007) — `law/中华人民共和国劳动争议调解仲裁法.md`
- **中华人民共和国社会保险法** (2010 / 2018 修正) — `law/中华人民共和国社会保险法.md`

> 来源: [FFMRyan/Chinese-Labor-Law](https://github.com/FFMRyan/Chinese-Labor-Law) (CC BY-SA)

## REGULATION 类型 (部门规章)

- **工资支付新规-2026** (2026) — `regulation/reg-wage-payment-2026.md`
- **社保基数新规-2026** (2026) — `regulation/reg-social-base-2026.md`
- **劳务派遣新规-2026** (2026) — `regulation/reg-dispatch-must-2026.md`
- **增值税新政-劳务派遣-2026** (2026) — `regulation/reg-vat-dispatch-2026.md`
- **个税年度汇算-2026** (2026) — `regulation/reg-iit-annual-2026.md`
- **工伤认定-2026** (2026) — `regulation/reg-work-injury-recognition-2026.md`
- **竞业限制-2026** (2026) — `regulation/reg-non-compete-2026.md`
- **金税四期预警-2026** (2026) — `regulation/reg-cb-correction-2026.md`
- **试用期规范-2026** (2026) — `regulation/reg-probation-2026.md`

## GBrain 集成

```bash
# 1. 导入 (不嵌入, 速度快)
gbrain import D:\gbrain_data\_legal_corpus --no-embed --type law
gbrain import D:\gbrain_data\_legal_corpus --no-embed --type regulation

# 2. 嵌入 (PGLite 锁释放后, 5min)
gbrain embed --all

# 3. 链接 (global_basename=true 已设)
gbrain extract links --source db
```

## GitHub 上传 (老明)

所有 frontmatter 兼容 GitHub markdown + GBrain PGLite, 可直接:
```bash
cd D:\gbrain_data\_legal_corpus
git init
git add .
git commit -m 'feat: 18 部法律 (14 自建 + 4 FFMRyan) + 9 个 2026 法规'
git remote add origin https://github.com/<user>/china-law-corpus.git
git push -u origin main
```