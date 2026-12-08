# Property Rental Management System

A Django application for managing rental properties, tenants, rental agreements, and rent payments. This project follows the **Evening Students, Group 3** assignment in the [Django Learning Hub](https://abdifatahyasin1.github.io/django-learning-hub/).

## Features

- Register and manage rental properties and property types.
- Search properties by title, location, address, or type; filter available, rented, or all properties.
- Register tenants and search by name, phone, email, or ID number.
- Create, update, end, and delete rental agreements.
- Keep each property's availability in sync with its active agreement.
- Record and search rent payments, and print payment receipts.
- View property, tenant, agreement, and payment totals on the dashboard.
- Make the public dashboard and available-property search accessible without signing in.
- Protect tenant, agreement, payment, and editing pages behind the staff-only Django Admin login.
- Keep tenant identities, payment totals, and management actions out of the public dashboard.
- Validate positive rent/payment amounts, agreement dates, and active rentals per property.

## Requirements

- A Python version supported by the Django version pinned in `requirements.txt`
- Django (see `requirements.txt`)

## Run locally on Windows

Open PowerShell in the project folder:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
py -m pip install -r requirements.txt
py manage.py migrate
py manage.py createsuperuser
py manage.py runserver
```

Visit `http://127.0.0.1:8000/` for the public dashboard and available listings. Select **Admin sign in** to authenticate as a staff user; successful sign-in returns to the management dashboard, where Payments and the other management pages are available. The SQLite database is stored in `db.sqlite3`.

To run the tests:

```powershell
py manage.py test
```

## Main sections

| Section | Purpose |
| --- | --- |
| Properties | Add properties, manage availability, and search rental listings |
| Property types | Organize properties into categories |
| Tenants | Store and search tenant contact details |
| Agreements | Link tenants to properties and manage rental periods |
| Payments | Record rent received and print receipts |
| Dashboard | Review portfolio and payment summaries |

## Suggested presentation flow

1. Sign in and explain that management pages are protected by Django authentication.
2. Show the dashboard totals and the available/rented property counts.
3. Search available properties by location, then show the all-properties filter.
4. Open a property and tenant record to demonstrate create, update, and delete safeguards.
5. Create an agreement for an available property and show its status change to rented.
6. Record a payment, open its receipt, then end the agreement and show the property become available.
7. Explain the model relationships and validation, then run `py manage.py test`.

## Evening Group 3

Project: **Property Rental Management System**

Suggested responsibility split; confirm it with the group before submission.

| Group member | Suggested responsibility |
| --- | --- |
| Suhayb Mohamed Hamud | Database models and migrations |
| Adem Mohamed Abdi | Property and property-type management |
| Mohamed Yousuf Elmi | Tenant and rental-agreement workflows |
| Wacays Said Ali | Payments, receipts, and dashboard |
| Mustafe Adan Abdi | Authentication, admin, and testing |
| Awo Mahamed Omar | Interface design and project documentation |

The group should confirm or replace these suggested roles with the actual division of work and maintain at least three meaningful GitHub commits per member.
