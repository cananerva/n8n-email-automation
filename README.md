# n8n Customer Email Automation

An **n8n + Google Sheets + Gmail** workflow that emails customers based on where they are in the sales process. It reads the customer list every morning, picks the right template for each person, and records what was sent so nobody receives the same email twice.

The school name and all customers are fictional.

![Workflow](screenshots/workflow.png)

> **Language note:** The README is in English. The workflow's node names, setting names, code comments, sheet columns and email texts are in Turkish.

## How it works

The workflow runs daily at 09:42 and reads the sheet. For each row it checks the customer's status (`Durum`), whether they allow emails, and whether they have already been emailed for that status. If a customer moves to a new status, for example from trial lesson to active student, they receive the email for the new status on the next run.

Emails are sent one at a time, and the date is written back to the sheet right after each one. If an email fails, that person is not marked as sent and is retried the next day, while the rest of the list continues.

| Status (`Durum`) | Meaning | Frequency |
| --- | --- | --- |
| Deneme Dersi Aldı Ama Satın Almadı | Took a trial lesson, did not purchase | Once |
| Formu Doldurdu Ama Deneme Almadı | Filled out the form, no trial lesson | Once |
| Deneme Dersi Aldı ve Satın Aldı (Aktif Öğrenci) | Purchased, active student | Once |
| Formu Doldurdu Ama Hiç Yanıt Vermedi | Filled out the form, never responded | Once |
| Blog Abonesi | Blog subscriber | Every 7 days |

## Files

- `workflow.json`: n8n workflow
- `potansiyel_musteriler.xlsx`: sample data, 25 fictional customers with `example.com` addresses
- `screenshots/`: workflow screenshot

## Setup

1. In n8n, use **Import from File** to import `workflow.json`.
2. Upload `potansiyel_musteriler.xlsx` to Google Drive and save it as a Google Sheet. The workflow needs these exact column names:

   ```
   Ad Soyad | Email | Durum | İlk İletişim Tarihi | E-posta İzni | Son Gönderim Tarihi | Son Gönderilen Durum
   ```

3. Create Google Sheets OAuth2 and Gmail OAuth2 credentials in n8n and select them in the two Google Sheets nodes and the Gmail node.
4. Open the **Ayarlar** node and fill in `tabloKimligi` (the part of the sheet URL between `/d/` and `/edit`) and `testEposta` (your own address).
5. Run the workflow manually. When the results look right, publish it.

## Settings

| Field | Description |
| --- | --- |
| `tabloKimligi`, `sayfaAdi` | Google Sheet ID and tab name |
| `testModu` | On by default. All emails go to `testEposta` instead of the customers |
| `testEposta` | Address that receives test emails |
| `okulAdi`, `siteAdresi` | Name and website used in the emails |
| `blogBasligi`, `blogAdresi` | Post shared with blog subscribers, update weekly |

Test mode also writes to the sheet, so repeat protection can be checked. Clear the last two columns before switching it off.

## Limitations

Unsubscribe requests are handled manually: set `E-posta İzni` to `Hayır` for anyone who replies asking to stop. Email addresses must be unique in the sheet. The workflow was tested end to end on n8n 2.50.20 against mock Google services.

Before pushing a re-exported workflow, clear the sheet ID and email address from the **Ayarlar** node.
