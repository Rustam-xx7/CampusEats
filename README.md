# 🍽️ CampusEats

**Pre-order, pay online, and pick up your food without standing in the canteen queue.**

CampusEats (shown in the app as **CSJMU Cafe**) is a mobile-first canteen ordering web app for a college campus. Students order and pay from their phones and follow their token status live. Kitchen staff manage incoming orders and menu availability from a dashboard.

> 💡 A personal project, pitched to my college's Innovation Foundation during an ideathon. It is a working prototype, not an official university service.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore%20%7C%20RTDB-FFCA28?logo=firebase&logoColor=black)
![Razorpay](https://img.shields.io/badge/Payments-Razorpay-0C2451?logo=razorpay)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-38BDF8?logo=tailwindcss&logoColor=white)

---

## 📌 The problem

Canteens get crowded during short breaks. Students lose time queuing to order, pay and collect, and the kitchen has no clear view of what is coming next.

## ✅ The solution

1. Browse the menu and add items to the cart.
2. Pay online through Razorpay (UPI, cards, net banking).
3. Get a queue token such as `CSJ-146`.
4. Track the order: **Pending → Cooking → Ready → Completed**.
5. Collect it at the counter.

## ✨ Features

### For students
- Browse the menu without signing in, with search and category filters
- Cart with quantity controls, kitchen instructions and quick presets
- Student subsidy coupon (flat ₹20) and bill breakdown
- Google sign-in
- Razorpay checkout with server-side payment signature verification
- Live order status, order history and one-tap reorder

### For kitchen staff
- Passcode-protected staff access, checked on the server
- Real-time feed of all orders, with list and Kanban views
- Status and station filters, plus search
- One-click order status updates
- Mark items as sold out, and add new menu items

### Demo-only UI (not wired up yet)
These appear in the interface to show the intended product:
- PA chime, voice call and KOT reprint
- Receipt PDF download and the tracking refresh message
- Star ratings (kept only until you leave the page)
- Rush mode (a visual toggle only)

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16.4 (App Router, Turbopack) |
| UI | React 19.3, Tailwind CSS 4 |
| State | React Context API |
| Authentication | Firebase Authentication (Google) |
| Menu and profiles | Cloud Firestore |
| Orders and queue | Firebase Realtime Database |
| Server-side Firebase | Firebase Admin SDK |
| Payments | Razorpay |
| Fonts and icons | Bebas Neue, Plus Jakarta Sans, Material Symbols |
| Design | Google Stitch mockups |

## 🏗️ Architecture

```mermaid
flowchart LR
    U[Student / Staff browser] -->|Google sign-in| A[Firebase Auth]
    U <-->|menu, profiles| F[(Cloud Firestore)]
    U <-->|live orders, queue| R[(Realtime Database)]
    U -->|API calls| N[Next.js API routes]
    U -->|checkout| P[Razorpay]
    N -->|create and verify| P
    N -->|Admin SDK| R
    N -->|Admin SDK| F
```

### Payment flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Next.js server
    participant P as Razorpay
    participant D as Realtime DB
    B->>S: POST /api/razorpay/create-order
    S->>P: Create order
    P-->>B: Checkout and payment
    B->>D: Save order (paymentStatus: pending)
    B->>S: POST /api/razorpay/verify (ID token + signature)
    S->>P: Fetch order status and amount
    S->>D: Mark paid
    D-->>B: Live update
```

The server checks the user's identity, the Razorpay signature, order ownership, payment status, the amount against the saved order total, and payment reuse.

## 📂 Project structure

```
CampusEats/
├── app/
│   ├── api/
│   │   ├── menu/              # Menu endpoint
│   │   ├── orders/[id]/       # Order endpoint
│   │   ├── razorpay/          # create-order, verify
│   │   └── staff/claim/       # Staff passcode check
│   ├── globals.css
│   ├── layout.js
│   └── page.js                # Single-page view switcher
├── components/
│   ├── views/                 # Home, Menu, Cart, Tracking, Orders, Admin
│   ├── AuthModal.jsx
│   ├── BottomNav.jsx
│   └── Header.jsx
├── context/AppContext.jsx     # Global state and business logic
├── data/menuData.js           # Fallback menu
├── lib/                       # Razorpay client helper
├── server/                    # Firebase client services and Admin SDK setup
├── public/                    # Logo and food images
└── stitch_csjmu_cafe_food_app/  # Design mockups and design system
```

> Despite its name, most of `server/` uses the Firebase **client** SDK and runs in the browser. Only `firebaseAdmin.js` is strictly server-side.

## 🚀 Getting started

### Prerequisites
- Node.js **22 or newer**
- A Firebase project
- A Razorpay account (Test Mode is enough)

### 1. Clone and install

```bash
git clone https://github.com/Rustam-xx7/CampusEats.git
cd CampusEats
npm install
```

### 2. Set up Firebase
1. Create a project and add a **Web app**.
2. Enable **Authentication → Google**.
3. Create a **Cloud Firestore** database and a **Realtime Database**.
4. Under **Project settings → Service accounts**, generate a private key.
5. Add your deployed domain under **Authentication → Settings → Authorized domains**.

### 3. Environment variables

Create `.env.local` in the project root:

```env
# Firebase web config
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_DATABASE_URL=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=

# Razorpay
NEXT_PUBLIC_RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=

# Server only
FIREBASE_SERVICE_ACCOUNT_JSON=   # whole service account JSON on one line
STAFF_PASSCODE=                  # use a long, hard-to-guess value
```

Never commit this file or put secrets in the source code. In Razorpay, keep automatic payment capture on, because verification expects the order to be `paid`.

### 4. Database security rules

These are a starting template based on how the app reads and writes data. Test them in the Firebase Rules Playground before relying on them.

<details>
<summary>Realtime Database rules</summary>

```json
{
  "rules": {
    "admins": {
      "$uid": { ".read": "auth != null && auth.uid === $uid", ".write": false }
    },
    "orders": {
      ".indexOn": ["userId"],
      ".read": "auth != null && (root.child('admins').child(auth.uid).val() === true || (query.orderByChild === 'userId' && query.equalTo === auth.uid))",
      "$orderId": {
        ".read": "auth != null && (data.child('userId').val() === auth.uid || root.child('admins').child(auth.uid).val() === true)",
        ".write": "auth != null && (root.child('admins').child(auth.uid).val() === true || (!data.exists() && newData.child('userId').val() === auth.uid && newData.child('paymentStatus').val() === 'pending'))"
      }
    },
    "orderQueue": {
      "counter": {
        ".read": "auth != null",
        ".write": "auth != null",
        ".validate": "(!data.exists() && newData.val() === 146) || newData.val() === data.val() + 1"
      },
      "items": {
        ".indexOn": ["orderNumber"],
        ".read": "auth != null && root.child('admins').child(auth.uid).val() === true",
        "$orderId": {
          ".write": "auth != null && (root.child('admins').child(auth.uid).val() === true || (!data.exists() && root.child('orders').child($orderId).child('userId').val() === auth.uid))"
        }
      }
    },
    "usedPayments": { ".read": false, ".write": false }
  }
}
```
</details>

<details>
<summary>Firestore rules</summary>

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isStaff() {
      return request.auth != null &&
        exists(/databases/$(database)/documents/admins/$(request.auth.uid));
    }
    match /menu/{itemId} {
      allow read: if true;
      allow write: if isStaff();
    }
    match /users/{uid} {
      allow read: if request.auth != null && request.auth.uid == uid;
      allow write: if request.auth != null && request.auth.uid == uid
                   && !('role' in request.resource.data);
    }
    match /admins/{uid} {
      allow read: if request.auth != null && request.auth.uid == uid;
      allow write: if false;
    }
  }
}
```
</details>

### 5. Add the menu to Firestore

Until the `menu` collection has documents, the app shows the fallback menu in `data/menuData.js`. Once it has any, only the Firestore items are shown.

**Before using the stock toggle**, copy every item from `data/menuData.js` into the `menu` collection, using the item's `id` as the document ID and keeping all its fields.

### 6. Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

| Command | Purpose |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Run the production build |
| `npm run lint` | Run ESLint |

## 👨‍🍳 Staff access

1. Sign in with Google.
2. Open your profile and select **Kitchen Staff**.
3. Enter the staff passcode.
4. The **Staff Dashboard** opens.

## 🔌 API routes

| Route | Method | Purpose |
|---|---|---|
| `/api/razorpay/create-order` | POST | Create a Razorpay order |
| `/api/razorpay/verify` | POST | Verify payment and mark the order paid (needs ID token) |
| `/api/staff/claim` | POST | Grant staff access with the passcode (needs ID token) |
| `/api/menu` | GET, POST, PATCH | Experimental; the UI talks to Firestore directly |
| `/api/orders/[id]` | GET, PATCH | Experimental; the UI talks to the Realtime Database directly |

## ☁️ Deployment

The app can be deployed on [Vercel](https://vercel.com):

1. Import the GitHub repository.
2. Add all the environment variables.
3. Deploy.
4. Add the deployed domain to Firebase's authorized domains.

## ⚠️ Current limitations

- Pricing and order creation need to move fully to the server before real-money use.
- The experimental menu and order API routes need proper authentication.
- GST is shown as 5% but charged as a flat ₹4.
- Stock counts are not reduced when orders are placed.
- No automated tests yet.

## 🗺️ Roadmap

- [ ] Server-side price calculation and order creation
- [ ] Razorpay webhooks for reliable payment confirmation
- [ ] Order-ready notifications
- [ ] Stock management and sales analytics
- [ ] Working receipts and ratings
- [ ] PWA support
- [ ] Multiple canteens and counters

## 👤 Author

**Rustam** · [@Rustam-xx7](https://github.com/Rustam-xx7)

Feedback and suggestions are welcome through GitHub Issues.
