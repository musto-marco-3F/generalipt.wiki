# Struttura Ambienti

| [SVILUPPO](https://github.com/musto-marco-3F/generalipt/wiki/Ambienti#ambienti-sviluppo) | [TEST](https://github.com/musto-marco-3F/generalipt/wiki/Ambienti#ambienti-test) | [CLIENTE](https://github.com/musto-marco-3F/generalipt/wiki/Ambienti#ambienti-cliente) |
| -------- | ----    | ------- |
| DEV1     | TEST1   | UAT     |
| DEV2     | TEST2   | SIT     |
| DEV3     | TEST3   | -       |

### Calendario rilasci
* Lunedì UAT
* Martedì SIT

***

## AMBIENTI SVILUPPO
| DEV1 | DEV2 | DEV3 |
| -------- | ----    | ------- |
|[Portal](https://b2bportal.dev1-pt.iiab.generali.com/#!/login) | [Portal](https://b2bportal.dev2-pt.iiab.generali.com/#!/login) | [Portal](https://b2bportal.dev3-pt.iiab.generali.com/#!/login)
[Pass Insurance](https://insurance.dev1-pt.iiab.generali.com/) | [Pass Insurance](https://insurance.dev2-pt.iiab.generali.com/) | [Pass Insurance](https://insurance.dev3-pt.iiab.generali.com/)|
|[CASI TEST](https://github.com/musto-marco-3F/generalipt/wiki/Casi-Test-Dev#dev1)|[CASI TEST](https://github.com/musto-marco-3F/generalipt/wiki/Casi-Test-Dev#dev2)|[CASI TEST](https://github.com/musto-marco-3F/generalipt/wiki/Casi-Test-Dev#dev3)|

### Utenti Dev
* user_test_sgue - PgAA_p4rH! (NON PIU' FUNZIONANTE)
* user_test_gpt - PgAA_p4rH!
* user_test_conf - PgAA_p4rH!
* user_test_acn - PgAA_p4rH!
* UFOR01 - VbD5FDAwBV



### DATABASE DEV1
* URL: jdbc:postgresql://psqliabgptuatpass001.postgres.database.azure.com:5432/passinsurance-dev1
* USER: developerswrite_dev1
* PWD: QM81kAqw4E2d0HfFAj98hD3r2p0F9TSasewPkUmj
### DATABASE DEV2
* URL: jdbc:postgresql://psqliabgptsitpass001.postgres.database.azure.com:5432/passinsurance-dev2
* USER: developerswrite_dev2
* PWD: QM81kAqw4E2d0HfFAj98hD3r2p0F9TSasewPkUmj
### DATABASE DEV3
* URL: jdbc:postgresql://psqliabgpttestpass001.postgres.database.azure.com:5432/passinsurance-dev3
* USER: developerswrite_dev3
* PWD: QM81kAqw4E2d0HfFAj98hD3r2p0F9TSasewPkUmj

***

## AMBIENTI TEST
| TEST1| TEST2 | TEST3 |
| -------- | ----    | ------- |
|[Portal](https://b2bportal.test1-pt.iiab.generali.com/#!/login) | [Portal](https://b2bportal.test2-pt.iiab.generali.com/#!/login) | [Portal](https://b2bportal.test3-pt.iiab.generali.com/#!/login)
[Pass Insurance](https://insurance.test1-pt.iiab.generali.com/) | [Pass Insurance](https://insurance.test2-pt.iiab.generali.com/) | [Pass Insurance](https://insurance.test3-pt.iiab.generali.com/)

### Utenti Test
* user_test_sgue - PgAA_p4rH!
* user_test_gpt - PgAA_p4rH!

### DATABASE TEST1 (TEST1 e TEST3 da confermare)
* URL: jdbc:postgresql://psqliabgptsitpass001.postgres.database.azure.com:5432/passinsurance-test1
* USER: developerswrite_test1
* PWD: TWfO8eOeCrmoc4ee8xI5rZE7pZqKE0oz2H834xao6fQ
### DATABASE TEST2
* URL: jdbc:postgresql://psqliabgptsitpass001.postgres.database.azure.com:5432/passinsurance-test2
* USER: developerswrite_test2
* PWD: TWfO8eOeCrmoc4ee8xI5rZE7pZqKE0oz2H834xao6fQ
### DATABASE TEST3
* URL: jdbc:postgresql://psqliabgptsitpass001.postgres.database.azure.com:5432/passinsurance-test3
* USER: developerswrite_test3
* PWD: TWfO8eOeCrmoc4ee8xI5rZE7pZqKE0oz2H834xao6fQ

***

## AMBIENTI CLIENTE (DA CONFERMARE)
| UAT | SIT |
| -------- | ---- |
|[Portal](https://b2bportal.uat-pt.iiab.generali.com) | [Portal](-) |
[Pass Insurance](-) | [Pass Insurance](-) |

### Utenti UAT/SIT
| Utente | Password |
| :--- | :--- |
| **UFOR01** | `JQaF4aQ6uanD` |
| **UFOR133** | `qM9fC6ymfpGn` |
| **UFOR245** | `4DGnM3up5Mps` |
| **UFOR290** | `qnUuFYA4kdGf` |
| **UFOR133** | `qM9fC6ymfpGn` |
| **UFOR245** | `4DGnM3up5Mps` |

### DATABASE UAT
* URL: jdbc:postgresql://psqliabgptuatpass001.postgres.database.azure.com:5432/passinsurance
* USER: usrsZZ_T11_RLE_Cloud_AZURE_DeveloperIABGPT_nonprod
* PWD: Si deve generare un token ad ogni accesso-> az account get-access-token --resource https://ossrdbms-aad.database.windows.net

### Utenti SIT
* user_test_sgue - PgAA_p4rH!
* user_test_gpt - PgAA_p4rH!

### Pipeline di refresh cache PT(Selezionare il branch di riferimento nella select di Environment)
[expire-cache](https://dev.azure.com/GeneraliInsuranceInABox/iiab-pt/_build?definitionId=1969)



