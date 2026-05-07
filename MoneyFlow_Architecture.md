# MoneyFlow — Arsitektur Lengkap & Panduan Teknis

## 1. Tech Stack Rekomendasi

### Frontend: React Native (Expo) + Next.js (Web)
| Layer | Teknologi | Alasan |
|---|---|---|
| Mobile | React Native + Expo | Cross-platform iOS & Android, ekosistem besar |
| Web Dashboard | Next.js 14 (App Router) | SSR/SSG, performa optimal |
| State Management | Zustand + React Query | Ringan, caching otomatis |
| Styling (Mobile) | NativeWind (Tailwind RN) | Konsisten dengan web |
| Styling (Web) | Tailwind CSS + shadcn/ui | Komponen siap pakai |
| Charts (Mobile) | Victory Native / Gifted Charts | FL_Chart alternative |
| Charts (Web) | Chart.js + react-chartjs-2 | Populer, kaya fitur |
| Notifikasi | Expo Notifications + OneSignal | Push notification lintas platform |
| Export | react-native-pdf / xlsx | PDF & Excel export |
| Storage | AsyncStorage + SQLite (Expo) | Offline-first |

### Backend: Node.js + PostgreSQL
| Layer | Teknologi |
|---|---|
| Runtime | Node.js 20 LTS |
| Framework | Express.js / Fastify |
| ORM | Prisma |
| Database | PostgreSQL 15 |
| Auth | JWT + Refresh Token |
| File Storage | Supabase Storage / AWS S3 |
| Cache | Redis |
| Queue | Bull (notifikasi async) |

---

## 2. Struktur Folder Proyek

```
moneyflow/
├── apps/
│   ├── mobile/                   # React Native (Expo)
│   │   ├── src/
│   │   │   ├── app/              # Expo Router screens
│   │   │   │   ├── (tabs)/
│   │   │   │   │   ├── index.tsx         # Dashboard
│   │   │   │   │   ├── wallets.tsx       # Multi-wallet
│   │   │   │   │   ├── history.tsx       # Riwayat transaksi
│   │   │   │   │   ├── analytics.tsx     # Charts & visualisasi
│   │   │   │   │   └── settings.tsx      # Pengaturan & budget
│   │   │   │   ├── transaction/
│   │   │   │   │   ├── add.tsx           # Quick Add screen
│   │   │   │   │   ├── [id].tsx          # Detail transaksi
│   │   │   │   │   └── transfer.tsx      # Transfer antar wallet
│   │   │   ├── components/
│   │   │   │   ├── ui/                   # Button, Card, Input, etc.
│   │   │   │   ├── charts/               # PieChart, BarChart, LineGraph
│   │   │   │   ├── wallet/               # WalletCard, WalletSelector
│   │   │   │   └── transaction/          # TransactionItem, QuickAdd
│   │   │   ├── stores/                   # Zustand stores
│   │   │   │   ├── useWalletStore.ts
│   │   │   │   ├── useTransactionStore.ts
│   │   │   │   └── useBudgetStore.ts
│   │   │   ├── hooks/                    # Custom hooks
│   │   │   ├── services/                 # API calls
│   │   │   ├── utils/
│   │   │   │   ├── currency.ts           # Format Rupiah
│   │   │   │   ├── export.ts             # PDF & Excel logic
│   │   │   │   └── budgetAlert.ts        # Alert logic
│   │   │   └── constants/
│   │   │       ├── categories.ts         # Daftar kategori
│   │   │       └── theme.ts              # Warna & typography
│   │   ├── app.json
│   │   └── package.json
│   │
│   └── web/                      # Next.js Dashboard
│       ├── src/
│       │   ├── app/
│       │   │   ├── dashboard/
│       │   │   ├── reports/
│       │   │   └── settings/
│       │   └── components/
│       └── package.json
│
├── packages/
│   ├── shared/                   # Shared types & utilities
│   │   ├── types/
│   │   │   ├── transaction.ts
│   │   │   ├── wallet.ts
│   │   │   └── budget.ts
│   │   └── utils/
│   │       └── calculations.ts
│   └── ui/                       # Shared UI components
│
└── backend/
    ├── src/
    │   ├── routes/
    │   │   ├── auth.ts
    │   │   ├── wallets.ts
    │   │   ├── transactions.ts
    │   │   ├── budgets.ts
    │   │   └── exports.ts
    │   ├── services/
    │   │   ├── budgetAlertService.ts
    │   │   ├── exportService.ts
    │   │   └── notificationService.ts
    │   ├── middleware/
    │   ├── prisma/
    │   │   └── schema.prisma
    │   └── index.ts
    └── package.json
```

---

## 3. Skema Database (PostgreSQL + Prisma)

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─── USER ───────────────────────────────────────────────
model User {
  id           String   @id @default(cuid())
  email        String   @unique
  name         String
  passwordHash String
  currency     String   @default("IDR")
  avatarUrl    String?
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  wallets      Wallet[]
  budgets      Budget[]
  categories   Category[]
}

// ─── WALLET ─────────────────────────────────────────────
model Wallet {
  id          String     @id @default(cuid())
  userId      String
  name        String                      // "Tunai", "BCA", "GoPay", dll
  type        WalletType @default(CASH)
  balance     Decimal    @db.Decimal(15, 2)
  color       String     @default("#6366F1") // Warna display
  icon        String     @default("wallet")
  isDefault   Boolean    @default(false)
  createdAt   DateTime   @default(now())
  updatedAt   DateTime   @updatedAt

  user              User          @relation(fields: [userId], references: [id])
  outgoingTransfers Transfer[]    @relation("FromWallet")
  incomingTransfers Transfer[]    @relation("ToWallet")
  transactions      Transaction[]
}

enum WalletType {
  CASH
  BANK
  E_WALLET
  INVESTMENT
}

// ─── CATEGORY ───────────────────────────────────────────
model Category {
  id       String          @id @default(cuid())
  userId   String?         // null = kategori default sistem
  name     String
  icon     String
  color    String
  type     TransactionType // INCOME atau EXPENSE

  user         User?         @relation(fields: [userId], references: [id])
  transactions Transaction[]
  budgets      Budget[]
}

// ─── TRANSACTION ────────────────────────────────────────
model Transaction {
  id          String          @id @default(cuid())
  walletId    String
  categoryId  String
  type        TransactionType
  amount      Decimal         @db.Decimal(15, 2)
  note        String?
  date        DateTime        @default(now())
  attachments String[]        // Array URL foto/lampiran
  isTransfer  Boolean         @default(false)
  transferId  String?         // Link ke Transfer record
  createdAt   DateTime        @default(now())
  updatedAt   DateTime        @updatedAt

  wallet      Wallet          @relation(fields: [walletId], references: [id])
  category    Category        @relation(fields: [categoryId], references: [id])
  transfer    Transfer?       @relation(fields: [transferId], references: [id])

  @@index([walletId, date])
  @@index([categoryId, date])
}

enum TransactionType {
  INCOME
  EXPENSE
}

// ─── TRANSFER ───────────────────────────────────────────
model Transfer {
  id           String   @id @default(cuid())
  fromWalletId String
  toWalletId   String
  amount       Decimal  @db.Decimal(15, 2)
  note         String?
  date         DateTime @default(now())
  createdAt    DateTime @default(now())

  fromWallet   Wallet        @relation("FromWallet", fields: [fromWalletId], references: [id])
  toWallet     Wallet        @relation("ToWallet", fields: [toWalletId], references: [id])
  transactions Transaction[]
}

// ─── BUDGET ─────────────────────────────────────────────
model Budget {
  id          String      @id @default(cuid())
  userId      String
  categoryId  String
  amount      Decimal     @db.Decimal(15, 2)
  period      BudgetPeriod @default(MONTHLY)
  alertAt     Int         @default(80)   // Persen (0-100) untuk trigger notif
  startDate   DateTime
  endDate     DateTime?   // null = ongoing
  createdAt   DateTime    @default(now())
  updatedAt   DateTime    @updatedAt

  user        User        @relation(fields: [userId], references: [id])
  category    Category    @relation(fields: [categoryId], references: [id])
  alerts      BudgetAlert[]
}

enum BudgetPeriod {
  WEEKLY
  MONTHLY
  YEARLY
}

// ─── BUDGET ALERT LOG ───────────────────────────────────
model BudgetAlert {
  id        String   @id @default(cuid())
  budgetId  String
  sentAt    DateTime @default(now())
  threshold Int      // Persentase saat alert dikirim
  spent     Decimal  @db.Decimal(15, 2)

  budget    Budget   @relation(fields: [budgetId], references: [id])
}
```

---

## 4. Logika Bisnis Utama

### 4a. Transfer Antar Wallet

```typescript
// backend/src/services/walletService.ts

export async function transferBetweenWallets(
  fromWalletId: string,
  toWalletId: string,
  amount: number,
  note?: string
) {
  return await prisma.$transaction(async (tx) => {
    // 1. Validasi saldo mencukupi
    const fromWallet = await tx.wallet.findUnique({ where: { id: fromWalletId } });
    if (!fromWallet || fromWallet.balance.lessThan(amount)) {
      throw new Error("Saldo tidak mencukupi");
    }

    // 2. Buat record Transfer
    const transfer = await tx.transfer.create({
      data: {
        fromWalletId,
        toWalletId,
        amount,
        note,
        date: new Date(),
      },
    });

    // 3. Buat 2 transaksi terhubung (otomatis di riwayat)
    const [debitTx, creditTx] = await Promise.all([
      tx.transaction.create({
        data: {
          walletId: fromWalletId,
          categoryId: TRANSFER_CATEGORY_ID,  // Kategori sistem "Transfer"
          type: "EXPENSE",
          amount,
          note: `Transfer ke ${toWalletId}`,
          isTransfer: true,
          transferId: transfer.id,
        },
      }),
      tx.transaction.create({
        data: {
          walletId: toWalletId,
          categoryId: TRANSFER_CATEGORY_ID,
          type: "INCOME",
          amount,
          note: `Transfer dari ${fromWalletId}`,
          isTransfer: true,
          transferId: transfer.id,
        },
      }),
    ]);

    // 4. Update saldo kedua wallet secara atomik
    await Promise.all([
      tx.wallet.update({
        where: { id: fromWalletId },
        data: { balance: { decrement: amount } },
      }),
      tx.wallet.update({
        where: { id: toWalletId },
        data: { balance: { increment: amount } },
      }),
    ]);

    return { transfer, debitTx, creditTx };
  });
}
```

### 4b. Budget Alert Logic

```typescript
// backend/src/services/budgetAlertService.ts

export async function checkBudgetAlerts(
  userId: string,
  categoryId: string,
  newExpenseAmount: number
) {
  const now = new Date();
  
  // Cari budget aktif untuk kategori ini
  const budget = await prisma.budget.findFirst({
    where: {
      userId,
      categoryId,
      startDate: { lte: now },
      OR: [{ endDate: null }, { endDate: { gte: now } }],
    },
  });

  if (!budget) return;

  // Hitung total pengeluaran periode ini
  const periodStart = getPeriodStart(budget.period, now);
  const { _sum } = await prisma.transaction.aggregate({
    where: {
      wallet: { userId },
      categoryId,
      type: "EXPENSE",
      isTransfer: false,
      date: { gte: periodStart },
    },
    _sum: { amount: true },
  });

  const totalSpent = (_sum.amount?.toNumber() ?? 0) + newExpenseAmount;
  const percentageUsed = (totalSpent / budget.amount.toNumber()) * 100;

  // Cek apakah sudah kirim alert di threshold ini
  const alreadyAlerted = await prisma.budgetAlert.findFirst({
    where: {
      budgetId: budget.id,
      sentAt: { gte: periodStart },
      threshold: { lte: Math.floor(percentageUsed) },
    },
  });

  if (!alreadyAlerted && percentageUsed >= budget.alertAt) {
    // Kirim notifikasi
    await sendBudgetNotification(userId, {
      categoryId,
      percentageUsed: Math.round(percentageUsed),
      spent: totalSpent,
      limit: budget.amount.toNumber(),
    });

    // Log alert
    await prisma.budgetAlert.create({
      data: {
        budgetId: budget.id,
        threshold: Math.floor(percentageUsed),
        spent: totalSpent,
      },
    });
  }
}

function getPeriodStart(period: BudgetPeriod, now: Date): Date {
  const d = new Date(now);
  switch (period) {
    case "WEEKLY":
      d.setDate(d.getDate() - d.getDay()); // Mulai minggu ini
      d.setHours(0, 0, 0, 0);
      return d;
    case "MONTHLY":
      return new Date(d.getFullYear(), d.getMonth(), 1);
    case "YEARLY":
      return new Date(d.getFullYear(), 0, 1);
  }
}
```

---

## 5. Chart.js Dashboard (Next.js / React)

### 5a. Pie Chart — Komposisi Pengeluaran

```tsx
// components/charts/ExpensePieChart.tsx
import { Pie } from 'react-chartjs-2';
import { Chart as ChartJS, ArcElement, Tooltip, Legend } from 'chart.js';

ChartJS.register(ArcElement, Tooltip, Legend);

const COLORS = ['#6366F1', '#14B8A6', '#F97316', '#EC4899', '#8B5CF6', '#22C55E'];

export function ExpensePieChart({ data }: { data: CategoryExpense[] }) {
  const chartData = {
    labels: data.map(d => d.category),
    datasets: [{
      data: data.map(d => d.amount),
      backgroundColor: COLORS,
      borderColor: 'transparent',
      borderWidth: 0,
      hoverOffset: 8,
    }],
  };

  const options = {
    responsive: true,
    plugins: {
      legend: {
        position: 'bottom' as const,
        labels: { padding: 16, usePointStyle: true, font: { size: 13 } },
      },
      tooltip: {
        callbacks: {
          label: (ctx: any) => ` Rp ${ctx.parsed.toLocaleString('id-ID')}`,
        },
      },
    },
    cutout: '65%', // Donut style
  };

  return <Pie data={chartData} options={options} />;
}
```

### 5b. Bar Chart — Perbandingan Bulanan

```tsx
// components/charts/MonthlyBarChart.tsx
import { Bar } from 'react-chartjs-2';
import { Chart as ChartJS, CategoryScale, LinearScale, BarElement, Tooltip, Legend } from 'chart.js';

ChartJS.register(CategoryScale, LinearScale, BarElement, Tooltip, Legend);

export function MonthlyBarChart({ months, incomes, expenses }: MonthlyBarProps) {
  const data = {
    labels: months,
    datasets: [
      {
        label: 'Pemasukan',
        data: incomes,
        backgroundColor: 'rgba(20, 184, 166, 0.85)',  // Teal
        borderRadius: 8,
        borderSkipped: false,
      },
      {
        label: 'Pengeluaran',
        data: expenses,
        backgroundColor: 'rgba(249, 115, 22, 0.85)', // Coral/Orange
        borderRadius: 8,
        borderSkipped: false,
      },
    ],
  };

  const options = {
    responsive: true,
    plugins: { legend: { position: 'top' as const } },
    scales: {
      x: { grid: { display: false } },
      y: {
        grid: { color: 'rgba(0,0,0,0.05)' },
        ticks: {
          callback: (value: number) => `Rp ${(value / 1_000_000).toFixed(0)}jt`,
        },
      },
    },
  };

  return <Bar data={data} options={options} />;
}
```

### 5c. Line Graph — Tren Saldo

```tsx
// components/charts/BalanceTrendLine.tsx
import { Line } from 'react-chartjs-2';

export function BalanceTrendLine({ dates, balances }: TrendProps) {
  const data = {
    labels: dates,
    datasets: [{
      label: 'Total Saldo',
      data: balances,
      borderColor: '#6366F1',
      backgroundColor: 'rgba(99, 102, 241, 0.08)',
      fill: true,
      tension: 0.4,
      pointRadius: 4,
      pointBackgroundColor: '#6366F1',
      pointBorderColor: '#fff',
      pointBorderWidth: 2,
    }],
  };

  const options = {
    responsive: true,
    plugins: { legend: { display: false } },
    scales: {
      x: { grid: { display: false } },
      y: {
        ticks: {
          callback: (v: number) => `Rp ${(v/1_000_000).toFixed(0)}jt`,
        },
      },
    },
    interaction: { intersect: false, mode: 'index' as const },
  };

  return <Line data={data} options={options} />;
}
```

---

## 6. Export Service

### PDF Export (pdfmake)

```typescript
// services/exportService.ts
import pdfMake from 'pdfmake/build/pdfmake';

export async function exportToPDF(transactions: Transaction[], period: string) {
  const docDefinition = {
    pageSize: 'A4',
    pageMargins: [40, 60, 40, 60],
    header: { text: 'MoneyFlow — Laporan Keuangan', style: 'header' },
    content: [
      { text: `Periode: ${period}`, style: 'subheader', margin: [0, 0, 0, 10] },
      {
        table: {
          widths: ['auto', '*', 'auto', 'auto', 'auto'],
          headerRows: 1,
          body: [
            ['Tanggal', 'Keterangan', 'Kategori', 'Wallet', 'Jumlah'],
            ...transactions.map(tx => [
              formatDate(tx.date),
              tx.note || '-',
              tx.category.name,
              tx.wallet.name,
              {
                text: `${tx.type === 'EXPENSE' ? '-' : '+'}Rp ${tx.amount.toLocaleString('id-ID')}`,
                color: tx.type === 'EXPENSE' ? '#EF4444' : '#22C55E',
              },
            ]),
          ],
        },
        layout: 'lightHorizontalLines',
      },
    ],
    styles: {
      header: { fontSize: 18, bold: true, color: '#6366F1', margin: [40, 20] },
      subheader: { fontSize: 12, color: '#6B7280' },
    },
  };

  return pdfMake.createPdf(docDefinition);
}
```

### Excel Export (SheetJS)

```typescript
import * as XLSX from 'xlsx';

export function exportToExcel(transactions: Transaction[], period: string) {
  const rows = transactions.map(tx => ({
    'Tanggal': formatDate(tx.date),
    'Tipe': tx.type === 'INCOME' ? 'Pemasukan' : 'Pengeluaran',
    'Kategori': tx.category.name,
    'Wallet': tx.wallet.name,
    'Jumlah': tx.amount,
    'Catatan': tx.note || '',
    'Transfer?': tx.isTransfer ? 'Ya' : 'Tidak',
  }));

  const ws = XLSX.utils.json_to_sheet(rows);
  const wb = XLSX.utils.book_new();

  // Styling header
  ws['!cols'] = [
    { wch: 12 }, { wch: 12 }, { wch: 18 }, { wch: 15 }, { wch: 15 }, { wch: 30 }, { wch: 10 }
  ];

  XLSX.utils.book_append_sheet(wb, ws, `Laporan ${period}`);
  XLSX.writeFile(wb, `MoneyFlow_${period}.xlsx`);
}
```

---

## 7. Color Palette & Design System

```typescript
// constants/theme.ts
export const COLORS = {
  // Primary
  indigo: {
    50:  '#EEF2FF',
    100: '#E0E7FF',
    500: '#6366F1',
    600: '#4F46E5',
    700: '#4338CA',
  },
  // Accent
  teal: {
    400: '#2DD4BF',
    500: '#14B8A6',
    600: '#0D9488',
  },
  // Highlight
  coral: {
    400: '#FB923C',
    500: '#F97316',
    600: '#EA580C',
  },
  // Neutral
  gray: {
    50:  '#F9FAFB',
    100: '#F3F4F6',
    800: '#1F2937',
    900: '#111827',
  },
  // Semantic
  success: '#22C55E',
  danger:  '#EF4444',
  warning: '#EAB308',
};

export const TYPOGRAPHY = {
  fontFamily: {
    display: 'Sora',      // Judul tebal & modern
    body:    'Plus Jakarta Sans', // Body teks readable
    mono:    'JetBrains Mono',   // Angka & kode
  },
};
```

---

## 8. API Endpoints

```
AUTH
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/refresh
POST   /api/auth/logout

WALLETS
GET    /api/wallets                    # List semua wallet user
POST   /api/wallets                    # Buat wallet baru
PATCH  /api/wallets/:id                # Update wallet
DELETE /api/wallets/:id                # Hapus wallet
POST   /api/wallets/transfer           # Transfer antar wallet

TRANSACTIONS
GET    /api/transactions               # List dengan filter & pagination
POST   /api/transactions               # Tambah transaksi
GET    /api/transactions/:id           # Detail
PATCH  /api/transactions/:id           # Edit
DELETE /api/transactions/:id           # Hapus
POST   /api/transactions/:id/attach    # Upload foto lampiran

BUDGETS
GET    /api/budgets                    # List budget
POST   /api/budgets                    # Buat budget baru
PATCH  /api/budgets/:id                # Update budget / threshold
GET    /api/budgets/status             # Status semua budget periode aktif

ANALYTICS
GET    /api/analytics/summary          # Total income, expense, balance
GET    /api/analytics/by-category      # Breakdown per kategori
GET    /api/analytics/trend            # Data tren saldo (line chart)
GET    /api/analytics/monthly          # Perbandingan bulanan (bar chart)

EXPORT
GET    /api/export/pdf                 # ?from=&to=&walletId=
GET    /api/export/excel               # ?from=&to=&walletId=
```

---

## 9. Panduan UI/UX — Quick Add Flow

**Target: Input transaksi dalam ≤ 3 tap**

```
Tap 1 → Tekan FAB "+" di bottom bar
Tap 2 → Pilih tipe (Pengeluaran / Pemasukan)  [pre-selected: Pengeluaran]
Input  → Ketik nominal (numpad muncul otomatis)
Tap 3 → Pilih kategori (grid ikon, scroll horizontal)
Tap 4 → [Opsional] Wallet, Catatan, Foto
Tap 5 → Simpan ✓
```

**Bottom Navigation:**
```
[Dashboard] [Riwayat] [+] [Analitik] [Pengaturan]
```

Elemen FAB "+" di tengah dengan warna Indigo + shadow glow.
