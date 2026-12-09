# 🔐 Захист інформації

Узагальнені методички до практичних робіт: команди, пояснення, контрольні питання.

## 📚 Практичні

| Практична | Тема | Розділи |
|---|---|---|
| 🐧 [Lab1](Lab1/README.md) | Захист ОС Linux | [1 Облікові записи](Lab1/1-accounts.md) · [2 Пошук файлів](Lab1/2-files-search.md) · [3 Права](Lab1/3-permissions.md) · [4 sudo, ACL](Lab1/4-sudo-acl.md) · [5 Процеси, мережа](Lab1/5-processes-network.md) · [6 PAM](Lab1/6-pam.md) · [7 Додатково](Lab1/7-extras.md) · [8 Контрольні питання](Lab1/8-control-questions.md) |
| 🪟 [Lab2](Lab2%20/README.md) | Механізми захисту Windows | [1 Токен доступу](Lab2%20/1-accounts-token.md) · [2 Політики](Lab2%20/2-policy-secpool.md) · [3 Групи, квоти](Lab2%20/3-users-groups-quota.md) · [4 NTFS ACL](Lab2%20/4-ntfs-acl.md) · [5 Аудит](Lab2%20/5-audit.md) · [6 EFS](Lab2%20/6-efs.md) · [7 Додатково](Lab2%20/7-extras.md) · [8 Контрольні питання](Lab2%20/8-control-questions.md) |
| 🔑 [Lab3](Lab3/README.md) | Криптографічні механізми захисту даних | [1 SSH](Lab3/1-ssh.md) · [2 GPG](Lab3/2-gpg.md) · [3 SSL/openssl](Lab3/3-ssl.md) · [4 Контрольні питання](Lab3/4-control-questions.md) |
| 🛡️ [Lab4](Lab4/README.md) | Механізми атак | [1 Переповнення буфера](Lab4/1-buffer-overflow.md) · [2 Аналіз стека](Lab4/2-stack-analysis.md) · [3 SQL-ін'єкція](Lab4/3-sql-injection.md) · [4 XSS](Lab4/4-xss.md) · [5 Контрольні питання](Lab4/5-control-questions.md) |

## 🗂 Як користуватись

- 📝 Кожен `.md` — окремий розділ із поясненням і командами
- 📖 `README.md` у лабі — вступ і порядок виконання
- ✏️ Заготовки в командах пишуться так: `<ЩОСЬ_ВЕЛИКИМИ>`. Підстав своє значення і прибери дужки `<` `>`
- ❓ `*-control-questions.md` — питання для самоперевірки

## 🖥 Стенди

- Lab1: Linux
- Lab2: Windows 10/11, будь-яка редакція
- Lab3: два стенди в одній мережі Host-only, Kali (клієнт) і Ubuntu (сервер)
- Lab4: підготовлена VM Red Hat Linux 9 Shrike (у мережі Host-only з хостом для завдань із SQLi та XSS)
