---
title: Navigation and lists
description: "NomaUBL's Navigation & lists setting (Setup → Administration → Settings → Views & UI): the dashboard cache that keeps the IT dashboard's documents processed per day, the default periods recorded in the implementation report, the start page, the navigation and the default sizes of the lists."
keywords: [NomaUBL, settings, navigation and lists, dashboard cache, default period, start page, rows per page, rows loaded, implementation report, JD Edwards, SAP, NetSuite, custom ERP]
---

# Navigation and lists

**Navigation & lists** is one of the [global settings](./system/global.md). Access: **Setup → Administration → Settings → Views & UI → Navigation & lists**. It gathers the start page, the navigation, the default periods, the default sizes of the lists and the dashboard cache, in five groups. Like every setting, it is a form whose fields keep NomaUBL's labels — see [Settings Overview](./settings-overview.md#setting-forms).

Each dashboard opens on its own period — the current month for the [Billing overview](../application/billing-overview.md), the last 30 days for [Operations](../application/dashboard.md), the current year for [Statistics](../application/statistics.md) — and each list keeps the sort and sizes of its [list view](./list-views.md).

---

## Settings › Navigation & lists \{#navigation-and-lists\}

### Dashboard cache \{#dashboard-cache\}

| Field | Default | Description |
|---|---|---|
| **Cache (minutes)** | 60 | How long NomaUBL keeps the *documents processed per day* of the [IT dashboard](../application/tech-dashboard.md), the same for every user: within that time the figures are not counted again. The IT dashboard's **Refresh** counts them again at once. `0` = always count. |

The IT dashboard says when NomaUBL counted them.

### Default periods \{#default-periods\}

| Field | Default | Description |
|---|---|---|
| **Every view** | This month | The period recorded for every view. |
| **Per view** | Same as every view | One field per view, to record another period: *Billing overview*, *Operations dashboard*, *Statistics*, *Invoices*, *E-Documents*, *Diagnostics*, *Integration errors*, *Processing log*, *Reports › Integrity*. |

The values are listed, view by view, in the [implementation report](../application/reports/implementation-report.md). They are stored as `defaultPeriod` and `defaultPeriod.<view>`.

### Start page \{#start-page\}

| Field | Default | Description |
|---|---|---|
| **After sign-in** | Billing overview | A page of NomaUBL: *Billing overview*, *Operations dashboard*, *Statistics*, *IT dashboard*, *Invoices*, *E-Documents*, *E-reporting*, *VAT declaration*, *Diagnostics*, *Reports* or *Explorer*. Stored as `startPage`. |

### Navigation \{#navigation\}

| Field | Default | Description |
|---|---|---|
| **Auto collapse** | — | Folds NomaUBL's menu to its icons. Stored as `navAutoCollapse`. |

### Lists \{#lists\}

| Field | Default | Description |
|---|---|---|
| **Rows per page** | 50 | Rows per page of a list that has no value of its own. Stored as `defaultPageSize`. |
| **Rows loaded** | 100 000 | Rows read per refresh of a list that has no value of its own. Stored as `defaultMaxRows`. |

The lists of the screens take their sort, their rows per page and the rows read at most from their own [list view](./list-views.md) — *Sort and sizes*.

---

## Tips & best practices

- **Lower the dashboard cache on a busy instance** when the operations team watches the documents processed during a batch; raise it when the IT dashboard is opened by many users.
- **Set each list's sizes in its list view.** *Sort and sizes* of [List Views](./list-views.md) is where a list's rows per page and rows read at most are changed.
