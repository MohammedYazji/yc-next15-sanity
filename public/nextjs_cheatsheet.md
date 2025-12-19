# Next.js Complete Cheat Sheet 🚀

## 📚 Table of Contents
1. [Getting Started](#getting-started)
2. [Project Structure](#project-structure)
3. [Routing](#routing)
4. [Data Fetching](#data-fetching)
5. [Rendering Strategies](#rendering-strategies)
6. [API Routes](#api-routes)
7. [Styling](#styling)
8. [Image Optimization](#image-optimization)
9. [Fonts](#fonts)
10. [Metadata & SEO](#metadata--seo)
11. [Server & Client Components](#server--client-components)
12. [State Management](#state-management)
13. [Middleware](#middleware)
14. [Authentication](#authentication)
15. [Deployment](#deployment)
16. [Performance Optimization](#performance-optimization)
17. [Advanced Features](#advanced-features)

---

## 🎯 Getting Started

### Installation
```bash
# Create new Next.js app
npx create-next-app@latest my-app

# With options
npx create-next-app@latest my-app --typescript --tailwind --app

# Navigate to project
cd my-app

# Run development server
npm run dev
# App runs on http://localhost:3000
```

### Manual Setup
```bash
npm install next@latest react@latest react-dom@latest
```

### package.json Scripts
```json
{
  "scripts": {
    "dev": "next dev",           // Development server
    "build": "next build",       // Production build
    "start": "next start",       // Start production server
    "lint": "next lint"          // Run ESLint
  }
}
```

---

## 📁 Project Structure

```
my-app/
├── app/                    # App Router (Next.js 13+)
│   ├── layout.js          # Root layout
│   ├── page.js            # Home page
│   ├── loading.js         # Loading UI
│   ├── error.js           # Error UI
│   ├── not-found.js       # 404 page
│   ├── global.css         # Global styles
│   └── api/               # API routes
├── public/                # Static assets
├── components/            # React components
├── lib/                   # Utility functions
├── styles/                # CSS files
├── middleware.js          # Middleware
├── next.config.js         # Next.js configuration
└── package.json
```

---

## 🛣️ Routing

### App Router (Next.js 13+)

#### File-based Routing
```
app/
├── page.js                # / → Home
├── about/
│   └── page.js            # /about
├── blog/
│   ├── page.js            # /blog
│   └── [slug]/
│       └── page.js        # /blog/post-1
└── dashboard/
    ├── layout.js          # Shared layout
    ├── page.js            # /dashboard
    └── settings/
        └── page.js        # /dashboard/settings
```

#### Dynamic Routes
```jsx
// app/blog/[slug]/page.js
export default function Post({ params }) {
  return <h1>Post: {params.slug}</h1>
}

// Catch-all: app/shop/[...slug]/page.js
// Matches: /shop/clothes, /shop/clothes/tops

// Optional catch-all: app/shop/[[...slug]]/page.js
// Matches: /shop, /shop/clothes, /shop/clothes/tops
```

#### Route Groups (Organization Only)
```
app/
├── (marketing)/           # Not in URL
│   ├── about/
│   └── blog/
└── (shop)/
    ├── products/
    └── cart/
```

#### Parallel Routes
```
app/
├── @team/
│   └── page.js
├── @analytics/
│   └── page.js
└── layout.js              # Renders both slots
```

```jsx
// layout.js
export default function Layout({ children, team, analytics }) {
  return (
    <>
      {children}
      {team}
      {analytics}
    </>
  )
}
```

#### Intercepting Routes
```
app/
├── photos/
│   ├── [id]/
│   │   └── page.js
│   └── (..)photo/[id]/    # Intercepts from parent
│       └── page.js
```

### Navigation

#### Link Component
```jsx
import Link from 'next/link'

<Link href="/about">About</Link>
<Link href="/blog/post-1">Post</Link>
<Link href={{ pathname: '/blog/[slug]', query: { slug: 'post-1' } }}>
  Post
</Link>

// With active state
<Link href="/about" className={pathname === '/about' ? 'active' : ''}>
  About
</Link>
```

#### useRouter Hook
```jsx
'use client'
import { useRouter } from 'next/navigation'

export default function Page() {
  const router = useRouter()
  
  return (
    <button onClick={() => router.push('/dashboard')}>
      Dashboard
    </button>
  )
}

// Methods
router.push('/dashboard')           // Navigate
router.replace('/login')            // Replace history
router.refresh()                    // Refresh data
router.prefetch('/dashboard')       // Prefetch route
router.back()                       // Go back
router.forward()                    // Go forward
```

#### usePathname & useSearchParams
```jsx
'use client'
import { usePathname, useSearchParams } from 'next/navigation'

export default function Nav() {
  const pathname = usePathname()
  const searchParams = useSearchParams()
  
  const search = searchParams.get('search')
  
  return <p>Current path: {pathname}</p>
}
```

---

## 📊 Data Fetching

### Server Components (Default)
```jsx
// app/posts/page.js
async function getPosts() {
  const res = await fetch('https://api.example.com/posts', {
    cache: 'force-cache' // SSG (default)
  })
  return res.json()
}

export default async function PostsPage() {
  const posts = await getPosts()
  
  return (
    <ul>
      {posts.map(post => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  )
}
```

### Fetch Options

#### Static (SSG) - Default
```jsx
fetch('https://...', { cache: 'force-cache' })
```

#### Dynamic (SSR)
```jsx
fetch('https://...', { cache: 'no-store' })
```

#### Revalidate (ISR)
```jsx
// Revalidate every 60 seconds
fetch('https://...', { next: { revalidate: 60 } })
```

### Route Segment Config
```jsx
// Force dynamic rendering
export const dynamic = 'force-dynamic'

// Revalidate route every 60 seconds
export const revalidate = 60

// Force static rendering
export const dynamic = 'force-static'

// Set fetch cache
export const fetchCache = 'default-cache'
```

### generateStaticParams
```jsx
// Generate static paths at build time
export async function generateStaticParams() {
  const posts = await fetch('https://...').then(res => res.json())
  
  return posts.map(post => ({
    slug: post.slug
  }))
}

export default function Post({ params }) {
  return <h1>{params.slug}</h1>
}
```

### Server Actions
```jsx
// app/actions.js
'use server'

export async function createPost(formData) {
  const title = formData.get('title')
  
  await db.posts.create({
    data: { title }
  })
  
  revalidatePath('/posts')
}

// app/new-post/page.js
import { createPost } from '../actions'

export default function NewPost() {
  return (
    <form action={createPost}>
      <input name="title" />
      <button type="submit">Create</button>
    </form>
  )
}
```

### Client-side Fetching
```jsx
'use client'
import { useState, useEffect } from 'react'

export default function Posts() {
  const [posts, setPosts] = useState([])
  
  useEffect(() => {
    fetch('/api/posts')
      .then(res => res.json())
      .then(setPosts)
  }, [])
  
  return <div>{/* render posts */}</div>
}
```

### SWR (Recommended for Client)
```jsx
'use client'
import useSWR from 'swr'

const fetcher = url => fetch(url).then(r => r.json())

export default function Profile() {
  const { data, error, isLoading } = useSWR('/api/user', fetcher)
  
  if (error) return <div>Failed to load</div>
  if (isLoading) return <div>Loading...</div>
  
  return <div>Hello {data.name}</div>
}
```

---

## 🎨 Rendering Strategies

### SSG (Static Site Generation)
```jsx
// Default - rendered at build time
export default async function Page() {
  const data = await fetch('https://...', { cache: 'force-cache' })
  return <div>{/* ... */}</div>
}
```

### SSR (Server-Side Rendering)
```jsx
// Rendered on each request
export const dynamic = 'force-dynamic'

export default async function Page() {
  const data = await fetch('https://...', { cache: 'no-store' })
  return <div>{/* ... */}</div>
}
```

### ISR (Incremental Static Regeneration)
```jsx
// Revalidate every 60 seconds
export const revalidate = 60

export default async function Page() {
  const data = await fetch('https://...')
  return <div>{/* ... */}</div>
}
```

### CSR (Client-Side Rendering)
```jsx
'use client'
import { useState, useEffect } from 'react'

export default function Page() {
  const [data, setData] = useState(null)
  
  useEffect(() => {
    fetch('https://...').then(res => res.json()).then(setData)
  }, [])
  
  return <div>{/* ... */}</div>
}
```

---

## 🔌 API Routes

### Basic API Route
```jsx
// app/api/hello/route.js
export async function GET(request) {
  return Response.json({ message: 'Hello' })
}

export async function POST(request) {
  const body = await request.json()
  return Response.json({ received: body })
}
```

### Dynamic API Routes
```jsx
// app/api/posts/[id]/route.js
export async function GET(request, { params }) {
  const { id } = params
  const post = await db.posts.find(id)
  return Response.json(post)
}

export async function DELETE(request, { params }) {
  const { id } = params
  await db.posts.delete(id)
  return Response.json({ success: true })
}
```

### Request & Response
```jsx
export async function POST(request) {
  // Read body
  const body = await request.json()
  
  // Read headers
  const contentType = request.headers.get('content-type')
  
  // Read URL params
  const { searchParams } = new URL(request.url)
  const query = searchParams.get('query')
  
  // Return response
  return new Response('Hello', {
    status: 200,
    headers: { 'Content-Type': 'text/plain' }
  })
}
```

### Cookies & Headers
```jsx
import { cookies, headers } from 'next/headers'

export async function GET() {
  // Cookies
  const cookieStore = cookies()
  const token = cookieStore.get('token')
  
  // Headers
  const headersList = headers()
  const userAgent = headersList.get('user-agent')
  
  return Response.json({ token, userAgent })
}
```

---

## 💅 Styling

### CSS Modules
```jsx
// app/components/Button.module.css
.button {
  background: blue;
  color: white;
}

// Button.js
import styles from './Button.module.css'

export default function Button() {
  return <button className={styles.button}>Click</button>
}
```

### Global CSS
```jsx
// app/layout.js
import './globals.css'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>{children}</body>
    </html>
  )
}
```

### Tailwind CSS
```jsx
// Install
npm install tailwindcss postcss autoprefixer
npx tailwindcss init -p

// tailwind.config.js
module.exports = {
  content: [
    './app/**/*.{js,ts,jsx,tsx}',
    './components/**/*.{js,ts,jsx,tsx}'
  ],
  theme: {
    extend: {}
  },
  plugins: []
}

// app/globals.css
@tailwind base;
@tailwind components;
@tailwind utilities;

// Usage
<div className="bg-blue-500 text-white p-4 rounded-lg">
  Hello
</div>
```

### CSS-in-JS (Styled Components)
```jsx
// next.config.js
const nextConfig = {
  compiler: {
    styledComponents: true
  }
}

// Component
'use client'
import styled from 'styled-components'

const Button = styled.button`
  background: blue;
  color: white;
  padding: 10px;
`

export default function Page() {
  return <Button>Click me</Button>
}
```

---

## 🖼️ Image Optimization

### Next Image Component
```jsx
import Image from 'next/image'

// Local image
import profilePic from './me.png'

<Image
  src={profilePic}
  alt="Picture of me"
  quality={75}
  placeholder="blur" // Automatic blur-up
/>

// Remote image
<Image
  src="https://example.com/photo.jpg"
  alt="Photo"
  width={500}
  height={300}
  priority // Load eagerly
/>

// Fill container
<div style={{ position: 'relative', width: '100%', height: '400px' }}>
  <Image
    src="/photo.jpg"
    alt="Photo"
    fill
    style={{ objectFit: 'cover' }}
  />
</div>
```

### Image Configuration
```jsx
// next.config.js
module.exports = {
  images: {
    domains: ['example.com', 'cdn.example.com'],
    remotePatterns: [
      {
        protocol: 'https',
        hostname: '**.example.com'
      }
    ],
    formats: ['image/avif', 'image/webp'],
    deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2048, 3840],
    imageSizes: [16, 32, 48, 64, 96, 128, 256, 384]
  }
}
```

---

## 🔤 Fonts

### Google Fonts
```jsx
// app/layout.js
import { Inter, Roboto_Mono } from 'next/font/google'

const inter = Inter({
  subsets: ['latin'],
  display: 'swap'
})

const robotoMono = Roboto_Mono({
  subsets: ['latin'],
  weight: ['400', '700'],
  variable: '--font-roboto-mono'
})

export default function RootLayout({ children }) {
  return (
    <html className={`${inter.className} ${robotoMono.variable}`}>
      <body>{children}</body>
    </html>
  )
}
```

### Local Fonts
```jsx
import localFont from 'next/font/local'

const myFont = localFont({
  src: './my-font.woff2',
  display: 'swap',
  variable: '--font-my-font'
})

export default function RootLayout({ children }) {
  return (
    <html className={myFont.variable}>
      <body>{children}</body>
    </html>
  )
}
```

---

## 🎯 Metadata & SEO

### Static Metadata
```jsx
// app/layout.js or page.js
export const metadata = {
  title: 'My App',
  description: 'My app description',
  keywords: ['Next.js', 'React', 'JavaScript'],
  authors: [{ name: 'John Doe' }],
  openGraph: {
    title: 'My App',
    description: 'My app description',
    url: 'https://myapp.com',
    siteName: 'My App',
    images: [
      {
        url: 'https://myapp.com/og.jpg',
        width: 1200,
        height: 630
      }
    ],
    locale: 'en_US',
    type: 'website'
  },
  twitter: {
    card: 'summary_large_image',
    title: 'My App',
    description: 'My app description',
    images: ['https://myapp.com/twitter.jpg']
  },
  robots: {
    index: true,
    follow: true,
    googleBot: {
      index: true,
      follow: true
    }
  },
  icons: {
    icon: '/favicon.ico',
    apple: '/apple-icon.png'
  }
}
```

### Dynamic Metadata
```jsx
export async function generateMetadata({ params }) {
  const post = await fetch(`https://api.example.com/posts/${params.id}`)
    .then(res => res.json())
  
  return {
    title: post.title,
    description: post.excerpt,
    openGraph: {
      images: [post.image]
    }
  }
}
```

### Template Metadata
```jsx
// app/layout.js
export const metadata = {
  title: {
    template: '%s | My App',
    default: 'My App'
  }
}

// app/blog/page.js
export const metadata = {
  title: 'Blog' // Becomes "Blog | My App"
}
```

---

## ⚡ Server & Client Components

### Server Components (Default)
```jsx
// app/posts/page.js
// This is a Server Component by default

async function getPosts() {
  const res = await fetch('https://api.example.com/posts')
  return res.json()
}

export default async function Posts() {
  const posts = await getPosts()
  
  return (
    <div>
      {posts.map(post => (
        <div key={post.id}>{post.title}</div>
      ))}
    </div>
  )
}

// Benefits:
// - Direct database/API access
// - No client bundle size
// - Server-side secrets safe
// - Better SEO
```

### Client Components
```jsx
'use client' // Required directive

import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  )
}

// Use when you need:
// - useState, useEffect, hooks
// - Event listeners
// - Browser APIs
// - Class components
```

### Composition Pattern
```jsx
// Server Component
import ClientComponent from './ClientComponent'

export default async function ServerComponent() {
  const data = await fetchData()
  
  return (
    <div>
      <h1>Server Content</h1>
      <ClientComponent data={data} />
    </div>
  )
}
```

### Passing Server Components as Props
```jsx
// Server Component can be passed to Client Component
<ClientTabGroup>
  <ServerComponent /> {/* Rendered on server */}
</ClientTabGroup>

// ClientTabGroup.js
'use client'

export default function ClientTabGroup({ children }) {
  return <div>{children}</div>
}
```

---

## 🔄 State Management

### Context API
```jsx
// app/providers.js
'use client'
import { createContext, useContext, useState } from 'react'

const ThemeContext = createContext()

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light')
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  )
}

export const useTheme = () => useContext(ThemeContext)

// app/layout.js
import { ThemeProvider } from './providers'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <ThemeProvider>
          {children}
        </ThemeProvider>
      </body>
    </html>
  )
}

// Usage in component
'use client'
import { useTheme } from './providers'

export default function ThemeToggle() {
  const { theme, setTheme } = useTheme()
  return <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
    Toggle
  </button>
}
```

### Zustand
```jsx
// Install
npm install zustand

// store/useStore.js
import { create } from 'zustand'

export const useStore = create((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 }))
}))

// Component
'use client'
import { useStore } from '@/store/useStore'

export default function Counter() {
  const { count, increment, decrement } = useStore()
  
  return (
    <div>
      <p>{count}</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
    </div>
  )
}
```

---

## 🛡️ Middleware

### Basic Middleware
```jsx
// middleware.js (root level)
import { NextResponse } from 'next/server'

export function middleware(request) {
  // Get pathname
  const { pathname } = request.nextUrl
  
  // Redirect
  if (pathname === '/old-page') {
    return NextResponse.redirect(new URL('/new-page', request.url))
  }
  
  // Rewrite
  if (pathname === '/hidden') {
    return NextResponse.rewrite(new URL('/actual-page', request.url))
  }
  
  // Add header
  const response = NextResponse.next()
  response.headers.set('x-custom-header', 'value')
  return response
}

// Specify which routes to run on
export const config = {
  matcher: [
    '/dashboard/:path*',
    '/api/:path*',
    '/((?!_next/static|_next/image|favicon.ico).*)'
  ]
}
```

### Authentication Middleware
```jsx
import { NextResponse } from 'next/server'

export function middleware(request) {
  const token = request.cookies.get('token')
  
  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url))
  }
  
  return NextResponse.next()
}

export const config = {
  matcher: '/dashboard/:path*'
}
```

### Geolocation
```jsx
export function middleware(request) {
  const country = request.geo?.country || 'US'
  const response = NextResponse.next()
  response.cookies.set('country', country)
  return response
}
```

---

## 🔐 Authentication

### NextAuth.js
```bash
npm install next-auth
```

```jsx
// app/api/auth/[...nextauth]/route.js
import NextAuth from 'next-auth'
import GithubProvider from 'next-auth/providers/github'
import CredentialsProvider from 'next-auth/providers/credentials'

const handler = NextAuth({
  providers: [
    GithubProvider({
      clientId: process.env.GITHUB_ID,
      clientSecret: process.env.GITHUB_SECRET
    }),
    CredentialsProvider({
      name: 'Credentials',
      credentials: {
        email: { label: "Email", type: "email" },
        password: { label: "Password", type: "password" }
      },
      async authorize(credentials) {
        const user = await verifyUser(credentials)
        if (user) return user
        return null
      }
    })
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) token.id = user.id
      return token
    },
    async session({ session, token }) {
      session.user.id = token.id
      return session
    }
  },
  pages: {
    signIn: '/login',
    signOut: '/logout',
    error: '/auth/error'
  }
})

export { handler as GET, handler as POST }

// app/providers.js
'use client'
import { SessionProvider } from 'next-auth/react'

export function AuthProvider({ children }) {
  return <SessionProvider>{children}</SessionProvider>
}

// Usage in component
'use client'
import { useSession, signIn, signOut } from 'next-auth/react'

export default function Component() {
  const { data: session, status } = useSession()
  
  if (status === 'loading') return <div>Loading...</div>
  
  if (session) {
    return (
      <>
        Signed in as {session.user.email}
        <button onClick={() => signOut()}>Sign out</button>
      </>
    )
  }
  
  return <button onClick={() => signIn()}>Sign in</button>
}

// Protected route (Server Component)
import { getServerSession } from 'next-auth'
import { redirect } from 'next/navigation'

export default async function ProtectedPage() {
  const session = await getServerSession()
  
  if (!session) {
    redirect('/login')
  }
  
  return <div>Protected content</div>
}
```

---

## 🚀 Deployment

### Vercel (Recommended)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Production deployment
vercel --prod
```

### Environment Variables
```bash
# .env.local (not committed)
DATABASE_URL=postgresql://...
API_KEY=abc123

# Access in code
process.env.DATABASE_URL

# Client-side variables (must start with NEXT_PUBLIC_)
NEXT_PUBLIC_API_URL=https://api.example.com

# In component
const apiUrl = process.env.NEXT_PUBLIC_API_URL
```

### Docker
```dockerfile
# Dockerfile
FROM node:18-alpine AS base

FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM base AS runner
WORKDIR /app
ENV NODE_ENV production
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
USER nextjs
EXPOSE 3000
ENV PORT 3000
CMD ["node", "server.js"]
```

```yaml
# docker-compose.yml
version: '3'
services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://...
```

---

## ⚡ Performance Optimization

### Code Splitting
```jsx
// Dynamic imports
import dynamic from 'next/dynamic'

const DynamicComponent = dynamic(() => import('./Component'), {
  loading: () => <p>Loading...</p>,
  ssr: false // Disable server-side rendering
})

export default function Page() {
  return <DynamicComponent />
}
```

### Lazy Loading
```jsx
'use client'
import { lazy, Suspense } from 'react'

const HeavyComponent = lazy(() => import('./HeavyComponent'))

export default function Page() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <HeavyComponent />
    </Suspense>
  )
}
```

### Bundle Analyzer
```bash
npm install @next/bundle-analyzer
```

```jsx
// next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true'
})

module.exports = withBundleAnalyzer({
  // your config
})

// Run analysis
ANALYZE=true npm run build
```

### Script Optimization
```jsx
import Script from 'next/script'

export default function Page() {
  return (
    <>
      {/* Load after page is interactive */}
      <Script src="https://example.com/script.js" strategy="lazyOnload" />
      
      {/* Load before page is interactive */}
      <Script src="https://example.com/script.js" strategy="beforeInteractive" />
      
      {/* Load after page hydration */}
      <Script src="https://example.com/script.js" strategy="afterInteractive" />
      
      {/* With callback */}
      <Script
        src="https://example.com/script.js"
        onLoad={() => console.log('Script loaded')}
      />
    </>
  )
}
```

### Streaming & Suspense
```jsx
// app/dashboard/page.js
import { Suspense } from 'react'

async function SlowComponent() {
  await new Promise(resolve => setTimeout(resolve, 3000))
  return <div>Slow data loaded</div>
}

export default function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <Suspense fallback={<div>Loading slow component...</div>}>
        <SlowComponent />
      </Suspense>
    </div>
  )
}
```

---

## 🎓 Advanced Features

### Internationalization (i18n)
```jsx
// next.config.js
module.exports = {
  i18n: {
    locales: ['en', 'fr', 'es'],
    defaultLocale: 'en',
    localeDetection: false
  }
}

// app/[lang]/layout.js
export async function generateStaticParams() {
  return [{ lang: 'en' }, { lang: 'fr' }, { lang: 'es' }]
}

export default function Layout({ children, params }) {
  return (
    <html lang={params.lang}>
      <body>{children}</body>
    </html>
  )
}

// Dictionary
const dictionaries = {
  en: () => import('./dictionaries/en.json').then(m => m.default),
  fr: () => import('./dictionaries/fr.json').then(m => m.default)
}

export const getDictionary = async (locale) => dictionaries[locale]()

// Usage
export default async function Page({ params: { lang } }) {
  const dict = await getDictionary(lang)
  return <h1>{dict.welcome}</h1>
}
```

### Edge Runtime
```jsx
// app/api/edge/route.js
export const runtime = 'edge' // Edge runtime

export async function GET(request) {
  return Response.json({ message: 'Hello from Edge' })
}

// Benefits: Fast cold starts, global deployment
```

### Incremental Adoption (Pages → App)
```jsx
// Can use both simultaneously
pages/
  ├── index.js          // pages router
  └── about.js          // pages router

app/
  ├── blog/
  │   └── page.js       // app router
  └── dashboard/
      └── page.js       // app router
```

### Custom Server
```jsx
// server.js
const { createServer } = require('http')
const { parse } = require('url')
const next = require('next')

const dev = process.env.NODE_ENV !== 'production'
const app = next({ dev })
const handle = app.getRequestHandler()

app.prepare().then(() => {
  createServer((req, res) => {
    const parsedUrl = parse(req.url, true)
    handle(req, res, parsedUrl)
  }).listen(3000, (err) => {
    if (err) throw err
    console.log('> Ready on http://localhost:3000')
  })
})

// package.json
{
  "scripts": {
    "dev": "node server.js",
    "build": "next build",
    "start": "NODE_ENV=production node server.js"
  }
}
```

### Parallel Data Fetching
```jsx
// Fetch in parallel
export default async function Page() {
  const [users, posts] = await Promise.all([
    fetch('https://api.example.com/users').then(r => r.json()),
    fetch('https://api.example.com/posts').then(r => r.json())
  ])
  
  return (
    <div>
      <Users data={users} />
      <Posts data={posts} />
    </div>
  )
}
```

### Sequential Data Fetching
```jsx
// Fetch sequentially (when second depends on first)
export default async function Page() {
  const user = await fetch('https://api.example.com/user/1')
    .then(r => r.json())
  
  const posts = await fetch(`https://api.example.com/users/${user.id}/posts`)
    .then(r => r.json())
  
  return <div>{/* render */}</div>
}
```

### Blocking vs Non-Blocking
```jsx
import { Suspense } from 'react'

// Blocking - waits for data
export default async function Page() {
  const data = await fetchData()
  return <Component data={data} />
}

// Non-blocking - streams UI
export default function Page() {
  return (
    <Suspense fallback={<Loading />}>
      <AsyncComponent />
    </Suspense>
  )
}

async function AsyncComponent() {
  const data = await fetchData()
  return <div>{data}</div>
}
```

### Error Boundaries
```jsx
// app/dashboard/error.js
'use client'

export default function Error({ error, reset }) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <p>{error.message}</p>
      <button onClick={() => reset()}>Try again</button>
    </div>
  )
}

// Global error
// app/global-error.js
'use client'

export default function GlobalError({ error, reset }) {
  return (
    <html>
      <body>
        <h2>Global Error!</h2>
        <button onClick={() => reset()}>Try again</button>
      </body>
    </html>
  )
}
```

### Loading UI
```jsx
// app/dashboard/loading.js
export default function Loading() {
  return (
    <div className="spinner">
      <div className="loading-spinner"></div>
    </div>
  )
}

// Or with Suspense boundaries
import { Suspense } from 'react'

export default function Dashboard() {
  return (
    <>
      <Suspense fallback={<UsersSkeleton />}>
        <Users />
      </Suspense>
      <Suspense fallback={<PostsSkeleton />}>
        <Posts />
      </Suspense>
    </>
  )
}
```

### Not Found Page
```jsx
// app/not-found.js
export default function NotFound() {
  return (
    <div>
      <h2>Not Found</h2>
      <p>Could not find requested resource</p>
    </div>
  )
}

// Programmatic 404
import { notFound } from 'next/navigation'

export default async function Page({ params }) {
  const post = await fetchPost(params.id)
  
  if (!post) {
    notFound()
  }
  
  return <div>{post.title}</div>
}
```

### Draft Mode (Preview Mode)
```jsx
// app/api/draft/route.js
import { draftMode } from 'next/headers'

export async function GET(request) {
  const draft = draftMode()
  draft.enable()
  return new Response('Draft mode enabled')
}

// Check draft mode
import { draftMode } from 'next/headers'

export default async function Page() {
  const { isEnabled } = draftMode()
  
  const posts = await fetch('https://...', {
    cache: isEnabled ? 'no-store' : 'force-cache'
  })
  
  return <div>{/* render */}</div>
}
```

### Revalidation
```jsx
// Time-based revalidation
export const revalidate = 3600 // every hour

// On-demand revalidation
import { revalidatePath, revalidateTag } from 'next/cache'

// app/actions.js
'use server'

export async function updatePost() {
  // Update database
  await db.posts.update(...)
  
  // Revalidate specific path
  revalidatePath('/blog')
  
  // Or revalidate by tag
  revalidateTag('posts')
}

// Tag fetch requests
fetch('https://...', {
  next: { tags: ['posts'] }
})
```

### Redirects & Rewrites
```jsx
// next.config.js
module.exports = {
  async redirects() {
    return [
      {
        source: '/old-blog/:path*',
        destination: '/blog/:path*',
        permanent: true
      },
      {
        source: '/admin',
        destination: '/dashboard',
        permanent: false
      }
    ]
  },
  
  async rewrites() {
    return [
      {
        source: '/api/:path*',
        destination: 'https://api.example.com/:path*'
      }
    ]
  },
  
  async headers() {
    return [
      {
        source: '/api/:path*',
        headers: [
          {
            key: 'Access-Control-Allow-Origin',
            value: '*'
          }
        ]
      }
    ]
  }
}

// Programmatic redirect
import { redirect } from 'next/navigation'

export default async function Page() {
  const session = await getSession()
  
  if (!session) {
    redirect('/login')
  }
  
  return <div>Protected</div>
}
```

### Custom Document & App
```jsx
// app/layout.js (Root Layout)
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <head>
        <link rel="icon" href="/favicon.ico" />
      </head>
      <body>
        <header>Global Header</header>
        {children}
        <footer>Global Footer</footer>
      </body>
    </html>
  )
}
```

### Web Vitals
```jsx
// app/components/web-vitals.js
'use client'

import { useReportWebVitals } from 'next/web-vitals'

export function WebVitals() {
  useReportWebVitals((metric) => {
    console.log(metric)
    
    // Send to analytics
    switch (metric.name) {
      case 'FCP':
        // First Contentful Paint
        break
      case 'LCP':
        // Largest Contentful Paint
        break
      case 'CLS':
        // Cumulative Layout Shift
        break
      case 'FID':
        // First Input Delay
        break
      case 'TTFB':
        // Time to First Byte
        break
    }
  })
  
  return null
}

// app/layout.js
import { WebVitals } from './components/web-vitals'

export default function Layout({ children }) {
  return (
    <html>
      <body>
        <WebVitals />
        {children}
      </body>
    </html>
  )
}
```

### MDX Support
```bash
npm install @next/mdx @mdx-js/loader @mdx-js/react
```

```jsx
// next.config.js
const withMDX = require('@next/mdx')({
  extension: /\.mdx?$/,
  options: {
    remarkPlugins: [],
    rehypePlugins: []
  }
})

module.exports = withMDX({
  pageExtensions: ['js', 'jsx', 'mdx', 'ts', 'tsx']
})

// app/blog/page.mdx
# My Blog Post

This is **markdown** content with React components!

<CustomComponent />

// Custom components in MDX
// mdx-components.js
export function useMDXComponents(components) {
  return {
    h1: ({ children }) => <h1 className="custom-h1">{children}</h1>,
    ...components
  }
}
```

### Testing

#### Jest
```bash
npm install -D jest @testing-library/react @testing-library/jest-dom
```

```jsx
// jest.config.js
const nextJest = require('next/jest')

const createJestConfig = nextJest({
  dir: './'
})

const customJestConfig = {
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
  testEnvironment: 'jest-environment-jsdom',
  moduleNameMapper: {
    '^@/(.*): '<rootDir>/$1'
  }
}

module.exports = createJestConfig(customJestConfig)

// jest.setup.js
import '@testing-library/jest-dom'

// Component test
import { render, screen } from '@testing-library/react'
import Home from '@/app/page'

describe('Home', () => {
  it('renders a heading', () => {
    render(<Home />)
    const heading = screen.getByRole('heading')
    expect(heading).toBeInTheDocument()
  })
})
```

#### Playwright (E2E)
```bash
npm install -D @playwright/test
npx playwright install
```

```jsx
// playwright.config.js
const { defineConfig } = require('@playwright/test')

module.exports = defineConfig({
  testDir: './e2e',
  webServer: {
    command: 'npm run dev',
    port: 3000
  }
})

// e2e/home.spec.js
import { test, expect } from '@playwright/test'

test('homepage has title', async ({ page }) => {
  await page.goto('http://localhost:3000')
  await expect(page).toHaveTitle(/My App/)
})
```

---

## 🔧 Configuration

### next.config.js
```jsx
module.exports = {
  // Base path
  basePath: '/docs',
  
  // Asset prefix (CDN)
  assetPrefix: 'https://cdn.example.com',
  
  // Environment variables
  env: {
    customKey: 'value'
  },
  
  // Redirects
  async redirects() {
    return [
      {
        source: '/old/:path*',
        destination: '/new/:path*',
        permanent: true
      }
    ]
  },
  
  // Rewrites
  async rewrites() {
    return [
      {
        source: '/api/:path*',
        destination: 'https://api.example.com/:path*'
      }
    ]
  },
  
  // Headers
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          {
            key: 'X-Custom-Header',
            value: 'value'
          }
        ]
      }
    ]
  },
  
  // Image optimization
  images: {
    domains: ['example.com'],
    formats: ['image/avif', 'image/webp']
  },
  
  // Compiler options
  compiler: {
    removeConsole: process.env.NODE_ENV === 'production',
    styledComponents: true
  },
  
  // Experimental features
  experimental: {
    serverActions: true,
    serverComponentsExternalPackages: ['package-name']
  },
  
  // Webpack config
  webpack: (config, { isServer }) => {
    if (!isServer) {
      config.resolve.fallback.fs = false
    }
    return config
  },
  
  // Output (standalone for Docker)
  output: 'standalone',
  
  // React strict mode
  reactStrictMode: true,
  
  // PoweredBy header
  poweredByHeader: false,
  
  // Compression
  compress: true,
  
  // Trailing slash
  trailingSlash: false
}
```

---

## 📦 Useful Packages

### UI Components
```bash
# shadcn/ui
npx shadcn-ui@latest init

# Headless UI
npm install @headlessui/react

# Radix UI
npm install @radix-ui/react-dialog
```

### Forms
```bash
# React Hook Form
npm install react-hook-form

# Zod (validation)
npm install zod @hookform/resolvers
```

```jsx
'use client'
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import * as z from 'zod'

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8)
})

export default function LoginForm() {
  const { register, handleSubmit, formState: { errors } } = useForm({
    resolver: zodResolver(schema)
  })
  
  const onSubmit = (data) => console.log(data)
  
  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email')} />
      {errors.email && <p>{errors.email.message}</p>}
      
      <input type="password" {...register('password')} />
      {errors.password && <p>{errors.password.message}</p>}
      
      <button type="submit">Submit</button>
    </form>
  )
}
```

### Data Fetching
```bash
# SWR
npm install swr

# React Query
npm install @tanstack/react-query

# Axios
npm install axios
```

### Database & ORM
```bash
# Prisma
npm install @prisma/client
npm install -D prisma

# Drizzle ORM
npm install drizzle-orm
```

### Analytics
```bash
# Vercel Analytics
npm install @vercel/analytics

# Google Analytics
npm install @next/third-parties
```

```jsx
// app/layout.js
import { Analytics } from '@vercel/analytics/react'
import { GoogleAnalytics } from '@next/third-parties/google'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
        <GoogleAnalytics gaId="G-XXXXXXXXXX" />
      </body>
    </html>
  )
}
```

---

## 🐛 Common Issues & Solutions

### Hydration Errors
```jsx
// Problem: Server/client mismatch

// Solution 1: Suppress hydration warning
<div suppressHydrationWarning>
  {new Date().toLocaleDateString()}
</div>

// Solution 2: Client-only rendering
'use client'
import { useEffect, useState } from 'react'

export default function ClientOnly({ children }) {
  const [mounted, setMounted] = useState(false)
  
  useEffect(() => setMounted(true), [])
  
  if (!mounted) return null
  
  return <>{children}</>
}
```

### Environment Variables Not Working
```bash
# Must restart dev server after changing .env files
npm run dev

# Client-side vars need NEXT_PUBLIC_ prefix
NEXT_PUBLIC_API_URL=https://api.example.com
```

### Images Not Loading
```jsx
// Add domain to next.config.js
module.exports = {
  images: {
    domains: ['example.com'],
    // or use remotePatterns
    remotePatterns: [
      {
        protocol: 'https',
        hostname: '**.example.com'
      }
    ]
  }
}
```

### CSS Not Working in Production
```jsx
// Ensure you're importing CSS in correct locations
// Global CSS: app/layout.js only
// CSS Modules: any component

// app/layout.js
import './globals.css'

// Component
import styles from './Component.module.css'
```

### "use client" Not Working
```jsx
// Ensure directive is at the very top
'use client'

import { useState } from 'react'
// ...
```

---

## 🎯 Best Practices

### 1. Use Server Components by Default
```jsx
// Default is Server Component (better performance)
export default async function Page() {
  const data = await fetchData()
  return <div>{data}</div>
}

// Only use 'use client' when needed
```

### 2. Colocation
```
app/
└── dashboard/
    ├── page.js
    ├── layout.js
    ├── loading.js
    ├── error.js
    ├── components/
    │   └── Chart.js
    └── utils/
        └── helpers.js
```

### 3. Data Fetching Patterns
```jsx
// ✅ Fetch in Server Components
export default async function Page() {
  const data = await fetchData()
  return <Component data={data} />
}

// ✅ Pass data as props
function Component({ data }) {
  return <div>{data}</div>
}

// ❌ Don't fetch in Client Components (unless needed)
'use client'
export default function Page() {
  const [data, setData] = useState(null)
  useEffect(() => {
    fetchData().then(setData)
  }, [])
  // Use Server Components instead!
}
```

### 4. Optimize Images
```jsx
// ✅ Always use next/image
import Image from 'next/image'
<Image src="/photo.jpg" alt="Photo" width={500} height={300} />

// ❌ Don't use <img>
<img src="/photo.jpg" alt="Photo" />
```

### 5. Metadata for SEO
```jsx
// ✅ Add metadata to every page
export const metadata = {
  title: 'Page Title',
  description: 'Page description'
}
```

### 6. Error Handling
```jsx
// Add error.js for error boundaries
// Add loading.js for loading states
// Add not-found.js for 404s
```

### 7. Use TypeScript
```bash
# Convert to TypeScript
npm install --save-dev typescript @types/react @types/node

# Rename files to .tsx
# Add tsconfig.json (auto-generated)
```

---

## 🚀 Quick Reference

### File Conventions
| File | Purpose |
|------|---------|
| `layout.js` | Shared UI for segment |
| `page.js` | Unique UI for route |
| `loading.js` | Loading UI |
| `error.js` | Error UI |
| `not-found.js` | 404 UI |
| `route.js` | API endpoint |
| `template.js` | Re-rendered layout |
| `default.js` | Parallel route fallback |

### Component Patterns
```jsx
// Server Component (default)
async function ServerComponent() {
  const data = await fetchData()
  return <div>{data}</div>
}

// Client Component
'use client'
function ClientComponent() {
  const [state, setState] = useState()
  return <button onClick={() => setState()}>Click</button>
}

// Async Client Component (not allowed)
// Use Server Component instead
```

### Fetch Options Quick Guide
```jsx
// Static (SSG) - Default
fetch(url, { cache: 'force-cache' })

// Dynamic (SSR)
fetch(url, { cache: 'no-store' })

// ISR (Revalidate)
fetch(url, { next: { revalidate: 60 } })

// Tag-based revalidation
fetch(url, { next: { tags: ['posts'] } })
```

### Router Methods
```jsx
router.push('/path')      // Navigate
router.replace('/path')   // Replace history
router.refresh()          // Refresh current route
router.prefetch('/path')  // Prefetch route
router.back()             // Go back
router.forward()          // Go forward
```

---

## 📚 Resources

### Official Docs
- **Docs**: https://nextjs.org/docs
- **Learn**: https://nextjs.org/learn
- **Blog**: https://nextjs.org/blog
- **Examples**: https://github.com/vercel/next.js/tree/canary/examples

### Community
- **Discord**: https://nextjs.org/discord
- **GitHub**: https://github.com/vercel/next.js
- **Reddit**: r/nextjs
- **Twitter**: @nextjs

### Video Resources
- **Vercel YouTube**: Next.js tutorials
- **Lee Robinson**: Next.js tips & tricks
- **Theo**: t3.gg - Full-stack Next.js

### Courses
- **Next.js Official Tutorial**: Free
- **Frontend Masters**: Next.js courses
- **Udemy**: Multiple Next.js courses

---

## 🎉 Congratulations!

You now have a complete Next.js reference guide! This cheat sheet covers:

✅ **Basics**: Setup, routing, navigation  
✅ **Data**: Fetching strategies, caching, revalidation  
✅ **Rendering**: SSG, SSR, ISR, CSR  
✅ **Styling**: CSS Modules, Tailwind, CSS-in-JS  
✅ **Optimization**: Images, fonts, performance  
✅ **Advanced**: Middleware, auth, deployment  
✅ **Best Practices**: Patterns and conventions

**Pro Tip**: Bookmark this cheat sheet and refer to it whenever you're building with Next.js. Happy coding! 🚀