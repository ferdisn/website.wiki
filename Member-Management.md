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
   * bagian dari siklus member management, tapi bukan mayor, cuma penyedia data. Kalo dari deskripsi existing, mereka kesulitan cari data orang di luar angkatan aktif, artinya khusus keperluan job ini harus ada flag yang menandakan orang-orang yang available untuk ditanya2in soal job regardless of its angkatan. Kebijakan dari BPH sendiri gmn? apakah privilege ikut job masih lekat ke orang yang registrasi ulang atau engga?
2. ulang tahun
   * pengingat ulang tahun (mungkin H-3)
   * pengingat hari H
   * sebagai tambahan bisa pake [SMS Gateway](SMS-Gateway "popup") untuk notifikasi SMS
3. pendataan anggota
   * apakah dibatasi dari anggota yang udah jelas diterima, atau mau cover case rekrutmen?
4. kehadiran

problem yang sering terjadi: ref #1 nyari ke mana apabila angkatan yang aktif habis