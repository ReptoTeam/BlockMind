# BlockMind

## فارسی

### معرفی
BlockMind یک چت‌بات هوش مصنوعی Web3 است؛ کاربر با کیف پول خود وارد می‌شود، اشتراکش را به‌صورت NFT روی بلاک‌چین می‌خرد و با مدل GPT گفت‌وگو می‌کند. عضویت و تاریخ انقضای اشتراک روی قرارداد هوشمند ثبت می‌شود، نه در یک دیتابیس مرکزی.

### امکانات
- اتصال کیف پول و ورود بدون نام کاربری و رمز عبور
- عضویت NFT روی زنجیره (ERC-721) با پلن‌های هفتگی و ماهانه
- بررسی وضعیت و انقضای اشتراک از روی قرارداد هوشمند
- چت با مدل GPT از طریق سرور Express و API اوپن‌ای‌آی
- رابط کاربری واکنش‌گرا با صفحات معرفی، ورود و چت

### تکنولوژی‌ها
- فرانت‌اند: Next.js و React
- قرارداد هوشمند: Solidity و Hardhat
- اتصال به بلاک‌چین: ethers.js و Web3Modal روی شبکه Polygon
- سرور چت: Node.js و Express
- هوش مصنوعی: OpenAI GPT

### ساختار پروژه
- `contracts/` — قرارداد هوشمند عضویت (`GPTMembership.sol`)
- `pages/` و `Components/` — صفحات و کامپوننت‌های رابط کاربری
- `Context/` و `Utils/` — مدیریت وضعیت کیف پول و توابع کمکی
- `server/` — سرور Express برای ارتباط با OpenAI
- `scripts/` — اسکریپت استقرار قرارداد

### اجرا
1. وابستگی‌ها را نصب کنید: `npm install`
2. قرارداد را کامپایل کنید: `npx hardhat compile`
3. متغیر محیطی `OPENAI_API_KEY` را طبق `.env.example` تنظیم کنید.
4. سرور چت را از پوشه `server/` اجرا کنید.
5. فرانت‌اند را اجرا کنید: `npm run dev`

ساخته تیم رپتو (Repto Team).

---

## English

### Overview
BlockMind is a Web3 AI chat dApp: users sign in with their wallet, buy a subscription as an on-chain NFT, and chat with a GPT model. Membership and subscription expiry live in a smart contract, not in a central database.

### Features
- Wallet connect sign-in, no username or password
- On-chain NFT membership (ERC-721) with weekly and monthly plans
- Subscription status and expiry read from the smart contract
- GPT chat through an Express server and the OpenAI API
- Responsive UI with landing, login, and chat pages

### Tech Stack
- Frontend: Next.js and React
- Smart contract: Solidity and Hardhat
- Blockchain access: ethers.js and Web3Modal on Polygon
- Chat server: Node.js and Express
- AI: OpenAI GPT

### Project Structure
- `contracts/` — membership smart contract (`GPTMembership.sol`)
- `pages/` and `Components/` — UI pages and components
- `Context/` and `Utils/` — wallet state and helper functions
- `server/` — Express server talking to OpenAI
- `scripts/` — contract deployment script

### Getting Started
1. Install dependencies: `npm install`
2. Compile the contract: `npx hardhat compile`
3. Set the `OPENAI_API_KEY` environment variable (see `.env.example`).
4. Run the chat server from the `server/` folder.
5. Run the frontend: `npm run dev`

Built by Repto Team.
