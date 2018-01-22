# Member Management
## API Design

| HTTP Verb | Endpoint | Description |
| ------------- | ------------- | ------------- |
| GET | /member | obtain all members |
| GET | /member/{id} | obtain single member |
| POST | /member | create new member |
| PUT | /member | update member |
| DELETE | /member/{id} | delete member |

## Web App

| HTTP Verb | Endpoint | Description |
| ------------- | ------------- | ------------- |
| GET | /member | obtain all members |
| GET | /member/{id} | obtain single member |
| POST | /member | create new member |
| PUT | /member | update member |
| DELETE | /member/{id} | delete member |
| GET | /member/{id}/edit | open form for edit |

PUT ga ada dalam form.method.

1. nyari sdm job
2. ulang tahun
3. pendataan anggota
   * pengingat ulang tahun (mungkin H-3)
   * pengingat hari H
   * sebagai tambahan bisa pake [SMS Gateway](SMS-Gateway "popup") untuk notifikasi SMS
4. kehadiran

problem yang sering terjadi: ref #1 nyari ke mana apabila angkatan yang aktif habis