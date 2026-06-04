# BranchCart Multi-Branch E-Commerce

Full-stack multi-branch e-commerce platform built with React Vite, JavaScript/JSX, Express, MongoDB/Mongoose, JWT, Cloudinary, and Socket.IO.

## Features

- Super admin dashboard for branches, branch-head approvals, customers, products, settings, and statistics.
- Branch head registration, pending approval flow, product management, and customer chat workspace.
- Google-style customer login endpoint, product browsing, filters, details, cart checkout, order history, wishlist-ready profile, and active chats.
- WhatsApp-like real-time chat with Socket.IO events for messages, typing, presence, read receipts, and image URL support.
- Responsive Tailwind UI with dark/light mode, reusable components, skeleton loading, error boundary, role-based routes, and API integration.

## Project Structure

```text
client/src/
  components/ layouts/ context/ hooks/ routes/ services/ pages/ utils/
server/src/
  config/ controllers/ middleware/ models/ routes/ sockets/ seed/ uploads/
```

## Local Setup

1. Install dependencies:

```bash
npm install
```

2. Create environment files:

```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```

3. Fill `server/.env` with MongoDB Atlas, JWT, and Cloudinary credentials.

4. Seed initial admin, branches, and sample products:

```bash
npm --workspace server run seed
```

5. Start backend and frontend in separate terminals:

```bash
npm run dev:server
npm run dev:client
```

Frontend: `http://localhost:5173`

Backend: `http://localhost:5000/api/health`

Default seeded super admin uses the values in `server/.env`:

```text
SUPER_ADMIN_EMAIL=admin@branchcart.local
SUPER_ADMIN_PASSWORD=Admin@12345
```

## Google OAuth

The frontend includes a demo Gmail login button that calls `/api/auth/google` with a mock verified profile. For production, connect Google Identity Services on the client, verify the ID token server-side, then pass the verified Google user profile to the same endpoint.

## Deployment

- Deploy `server` to Render, Railway, Fly.io, or an equivalent Node host.
- Set `MONGO_URI`, `JWT_SECRET`, `CLIENT_URL`, and Cloudinary variables in the server environment.
- Deploy `client` to Vercel/Netlify and set `VITE_API_URL` plus `VITE_SOCKET_URL` to the hosted backend.
- Enable WebSocket support on the backend host for Socket.IO chat.
- Run `npm --workspace client run build` during frontend deployment.

## Verification

The frontend production build and backend import checks were run successfully after dependency installation.
