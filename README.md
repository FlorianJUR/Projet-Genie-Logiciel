# Kitbox

Software engineering project, ECAM Brussels 2026-2027.

Kitbox sells cabinets in kit form. This application lets the customer or the seller encode an order in the shop, checks that the cabinet can be built, and manages the stock, the suppliers, the deposits and the invoices.

## Tech

- C# / .NET 8
- MySQL or MariaDB
- Windows Forms for the user interface

## Project structure

```
Kitbox.sln
src/
  Kitbox.UI         screens (Windows Forms)
  Kitbox.Business   business rules: parts of a locker, cabinet validation, orders, stock
  Kitbox.Data       database access (MySQL)
tests/
  Kitbox.Tests      unit tests (xUnit)
database/           SQL scripts
docs/               diagrams and report material
```

Dependencies only go one way: `UI -> Business` and `Data -> Business`. The business layer does not know about the screens or the database, so the rules can be tested on their own and new parts (shelves, drawers) can be added without changing what already works.

## Getting started

1. Install Visual Studio 2022 with the ".NET desktop development" workload.
2. Clone the repo and open `Kitbox.sln`.
3. Set `Kitbox.UI` as the startup project and run it.

Database setup will be added with task T24.

## Working with Git

- `main` : stable version, the one we show
- `develop` : where finished tasks are merged
- one branch per Jira task, named after its key, e.g. `feature/SCRUM-58-database-schema`

Put the Jira key in the commit messages too (`SCRUM-58 add parts table`), so the commits show up in the Jira ticket.

## Links

- Jira: https://florinor36.atlassian.net/jira/software/projects/SCRUM/boards/1
