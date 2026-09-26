# BrainHealth — Next.js Frontend Prompt
## Landing Page + Auth + Journal (Phase 1)

---

## Project Context

You are building the first phase of **BrainHealth** — an AI mental health support platform for Pakistani students. This phase covers exactly three things:

1. **Landing page** — for visitors who have not signed up
2. **Login + Signup pages** — authentication
3. **Journal page** — for signed-in patients only, visible in navbar after login

Nothing else. Do not build anything outside this scope.

---

## Tech Stack — Non-Negotiable

```
Framework:        Next.js 16 — App Router
Language:         TypeScript — strict mode enabled
Styling:          Tailwind CSS only
Data fetching:    TanStack Query v5 (@tanstack/react-query)
Forms:            React Hook Form + Zod validation
HTTP client:      Axios (single configured instance)
Icons:            lucide-react

State:            Zustand (auth state only)
Fonts:            Next/font (no external font imports)
Images:           Next/image only — never <img>
Navigation:       Next/link only — never <a href>
```

---

## Absolute Rules — NEVER Break These

```
❌ NEVER use <a href="/path"> for internal links
✅ ALWAYS use import Link from 'next/link'

❌ NEVER use <img src="">
✅ ALWAYS use import Image from 'next/image'

❌ NEVER fetch data directly in component body
✅ ALWAYS use TanStack Query useQuery / useMutation

❌ NEVER put logic in page files
✅ Page files import components only — all logic in hooks

❌ NEVER use inline styles (style={{}})
✅ ALWAYS use Tailwind classes

❌ NEVER store JWT in localStorage
✅ Store in httpOnly cookie via API response

❌ NEVER skip 'use client' on interactive components
✅ Every component using useState/useEffect/onClick needs 'use client'

❌ NEVER hardcode API URLs
✅ Always use process.env.NEXT_PUBLIC_API_URL

❌ NEVER use any TypeScript type
✅ Every variable, prop, response must be typed

❌ NEVER put API calls in useEffect directly
✅ Always wrap in TanStack Query hooks
```

---

## Folder Structure — Build Exactly This

```
brainhealth-frontend/
│
├── .env.local
├── next.config.ts
├── tsconfig.json
├── tailwind.config.ts
│
├── src/
│   │
│   ├── app/
│   │   ├── layout.tsx                    ← root layout
│   │   ├── page.tsx                      ← landing page (/)
│   │   │
│   │   ├── (auth)/                       ← route group — no shared layout
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   └── signup/
│   │   │       └── page.tsx
│   │   │
│   │   └── (dashboard)/                  ← route group — protected layout
│   │       ├── layout.tsx                ← auth guard + navbar
│   │       └── journal/
│   │           ├── page.tsx              ← journal list
│   │           └── new/
│   │               └── page.tsx          ← new journal entry
│   │
│   ├── components/
│   │   │
│   │   ├── landing/                      ← landing page sections
│   │   │   ├── Hero.tsx
│   │   │   ├── HowItWorks.tsx
│   │   │   ├── Features.tsx
│   │   │   ├── ForTherapists.tsx
│   │   │   └── Footer.tsx
│   │   │
│   │   ├── auth/                         ← auth page components
│   │   │   ├── LoginForm.tsx
│   │   │   ├── SignupForm.tsx
│   │   │   ├── GoogleAuthButton.tsx
│   │   │   └── PasswordStrength.tsx
│   │   │
│   │   ├── journal/                      ← journal components
│   │   │   ├── JournalList.tsx
│   │   │   ├── JournalCard.tsx
│   │   │   ├── JournalEditor.tsx
│   │   │   ├── EmotionBadge.tsx
│   │   │   └── CrisisAlert.tsx
│   │   │
│   │   ├── layout/                       ← shared layout
│   │   │   ├── Navbar.tsx
│   │   │   └── AuthGuard.tsx
│   │   │
│   │   └── ui/                           ← reusable primitives
│   │       ├── Button.tsx
│   │       ├── Input.tsx
│   │       ├── Card.tsx
│   │       ├── Badge.tsx
│   │       ├── Spinner.tsx
│   │       ├── EmptyState.tsx
│   │       └── ErrorMessage.tsx
│   │
│   ├── hooks/                            ← all data + logic hooks
│   │   ├── useAuth.ts                    ← auth state from Zustand
│   │   ├── useLogin.ts                   ← TanStack mutation
│   │   ├── useSignup.ts                  ← TanStack mutation
│   │   ├── useJournals.ts                ← TanStack query list
│   │   ├── useJournalDetail.ts           ← TanStack query single
│   │   └── useCreateJournal.ts           ← TanStack mutation
│   │
│   ├── lib/
│   │   ├── api.ts                        ← axios instance
│   │   ├── firebase.ts                   ← firebase config
│   │   ├── queryClient.ts                ← TanStack query client
│   │   └── utils.ts                      ← cn() and helpers
│   │
│   ├── store/
│   │   └── authStore.ts                  ← Zustand auth store
│   │
│   ├── types/
│   │   └── index.ts                      ← all TypeScript interfaces
│   │
│   ├── schemas/
│   │   ├── loginSchema.ts                ← Zod schema for login
│   │   ├── signupSchema.ts               ← Zod schema for signup
│   │   └── journalSchema.ts              ← Zod schema for journal
│   │
│   └── constants/
│       ├── emotions.ts                   ← emotion color mappings
│       └── routes.ts                     ← all route constants
```

---

## Design System

### Color Palette
```css
--primary:     #2563EB   /* blue-600  — buttons, active states */
--primary-dark:#1D4ED8   /* blue-700  — hover */
--secondary:   #7C3AED   /* violet-600 — AI elements, accents */
--success:     #059669   /* emerald-600 */
--warning:     #D97706   /* amber-600 */
--danger:      #DC2626   /* red-600 — crisis, high risk */
--bg:          #F8FAFC   /* slate-50 — page background */
--surface:     #FFFFFF   /* cards */
--border:      #E2E8F0   /* slate-200 */
--text:        #0F172A   /* slate-900 */
--muted:       #64748B   /* slate-500 */
```

### Tailwind Component Classes
```
Card:          bg-white rounded-2xl shadow-sm border border-slate-100 p-6
Button Primary: bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-xl 
                font-semibold transition-all duration-200 disabled:opacity-50
                disabled:cursor-not-allowed
Button Ghost:  bg-transparent hover:bg-slate-100 text-slate-700 px-6 py-3
               rounded-xl font-semibold transition-all duration-200
Input:         w-full border border-slate-200 rounded-xl px-4 py-3
               focus:ring-2 focus:ring-blue-500 focus:border-transparent
               outline-none text-slate-900 placeholder:text-slate-400
               disabled:bg-slate-50 disabled:cursor-not-allowed
Badge:         inline-flex items-center px-3 py-1 rounded-full text-xs font-medium
```

---

## TypeScript Types — src/types/index.ts

```typescript
// User and Auth
export interface User {
  id: string
  email: string
  name: string
  role: 'PATIENT' | 'THERAPIST' | 'ADMIN' | 'GUARDIAN'
  profileImage?: string
  isActive: boolean
  createdAt: string
}

export interface AuthTokens {
  accessToken: string
  refreshToken: string
}

export interface AuthResponse {
  user: User
  tokens: AuthTokens
}

// Journal
export type EmotionLabel =
  | 'joy' | 'sadness' | 'anger'
  | 'fear' | 'disgust' | 'surprise' | 'neutral'

export interface JournalEntry {
  id: string
  userId: string
  title?: string
  content: string
  detectedEmotion?: EmotionLabel
  emotionScore?: number
  isCrisis: boolean
  therapistComment?: string
  isReviewed: boolean
  createdAt: string
  updatedAt: string
}

export interface CreateJournalDTO {
  title?: string
  content: string
}

export interface JournalResponse {
  entry: JournalEntry
  emotionResult?: {
    emotion: EmotionLabel
    score: number
    isCrisis: boolean
  }
}

// API wrapper
export interface ApiResponse<T> {
  data: T
  message?: string
  statusCode: number
}

export interface PaginatedResponse<T> {
  data: T[]
  total: number
  page: number
  limit: number
}

// API error shape from NestJS
export interface ApiError {
  message: string
  statusCode: number
  timestamp: string
  path: string
}
```

---

## Zod Schemas — src/schemas/

### loginSchema.ts
```typescript
import { z } from 'zod'

export const loginSchema = z.object({
  email: z
    .string()
    .min(1, 'Email is required')
    .email('Please enter a valid email'),
  password: z
    .string()
    .min(1, 'Password is required')
    .min(6, 'Password must be at least 6 characters'),
})

export type LoginFormValues = z.infer<typeof loginSchema>
```

### signupSchema.ts
```typescript
import { z } from 'zod'

export const signupSchema = z.object({
  name: z
    .string()
    .min(1, 'Name is required')
    .min(2, 'Name must be at least 2 characters'),
  email: z
    .string()
    .min(1, 'Email is required')
    .email('Please enter a valid email'),
  password: z
    .string()
    .min(8, 'Password must be at least 8 characters')
    .regex(/[A-Z]/, 'Must contain at least one uppercase letter')
    .regex(/[0-9]/, 'Must contain at least one number'),
  confirmPassword: z.string().min(1, 'Please confirm your password'),
  role: z.enum(['PATIENT', 'THERAPIST']),
  acceptTerms: z
    .boolean()
    .refine((val) => val === true, 'You must accept the terms'),
}).refine(
  (data) => data.password === data.confirmPassword,
  {
    message: 'Passwords do not match',
    path: ['confirmPassword'],
  }
)

export type SignupFormValues = z.infer<typeof signupSchema>
```

### journalSchema.ts
```typescript
import { z } from 'zod'

export const journalSchema = z.object({
  title: z.string().max(100, 'Title too long').optional(),
  content: z
    .string()
    .min(1, 'Please write something')
    .min(10, 'Entry must be at least 10 characters')
    .max(5000, 'Entry too long'),
})

export type JournalFormValues = z.infer<typeof journalSchema>
```

---

## Zustand Store — src/store/authStore.ts

```typescript
import { create } from 'zustand'
import { persist, createJSONStorage } from 'zustand/middleware'
import type { User } from '@/types'

interface AuthState {
  user: User | null
  isAuthenticated: boolean
  isLoading: boolean
  setUser: (user: User | null) => void
  setLoading: (loading: boolean) => void
  logout: () => void
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      user: null,
      isAuthenticated: false,
      isLoading: true,

      setUser: (user) =>
        set({ user, isAuthenticated: !!user, isLoading: false }),

      setLoading: (isLoading) => set({ isLoading }),

      logout: () =>
        set({ user: null, isAuthenticated: false, isLoading: false }),
    }),
    {
      name: 'brainhealth-auth',
      storage: createJSONStorage(() => sessionStorage),
      // Only persist user — NOT tokens (tokens stay in httpOnly cookies)
      partialize: (state) => ({ user: state.user }),
    }
  )
)
```

---

## Axios Instance — src/lib/api.ts

```typescript
import axios, { type AxiosError, type AxiosResponse } from 'axios'
import type { ApiError } from '@/types'

const api = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL,
  headers: { 'Content-Type': 'application/json' },
  withCredentials: true, // sends httpOnly cookies automatically
  timeout: 10000,
})

// Request interceptor — attach access token from cookie header
api.interceptors.request.use(
  (config) => config,
  (error) => Promise.reject(error)
)

// Response interceptor — handle 401 globally
api.interceptors.response.use(
  (response: AxiosResponse) => response,
  async (error: AxiosError<ApiError>) => {
    if (error.response?.status === 401) {
      // Clear auth state and redirect
      if (typeof window !== 'undefined') {
        window.location.href = '/login'
      }
    }
    return Promise.reject(error)
  }
)

export default api
```

---

## TanStack Query Client — src/lib/queryClient.ts

```typescript
import { QueryClient } from '@tanstack/react-query'
import type { ApiError } from '@/types'
import { AxiosError } from 'axios'

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5,        // 5 minutes
      gcTime: 1000 * 60 * 10,           // 10 minutes
      retry: (failureCount, error) => {
        const axiosError = error as AxiosError<ApiError>
        // Do not retry on 401, 403, 404
        const noRetryStatuses = [401, 403, 404]
        if (noRetryStatuses.includes(axiosError.response?.status ?? 0)) {
          return false
        }
        return failureCount < 2
      },
      refetchOnWindowFocus: false,
    },
    mutations: {
      retry: false,
    },
  },
})
```

---

## Route Constants — src/constants/routes.ts

```typescript
export const ROUTES = {
  HOME: '/',
  LOGIN: '/login',
  SIGNUP: '/signup',
  JOURNAL: '/journal',
  JOURNAL_NEW: '/journal/new',
  JOURNAL_DETAIL: (id: string) => `/journal/${id}`,
} as const
```

---

## Emotion Constants — src/constants/emotions.ts

```typescript
export const EMOTION_STYLES: Record<string, string> = {
  joy:      'bg-yellow-100 text-yellow-800 border-yellow-200',
  sadness:  'bg-blue-100 text-blue-800 border-blue-200',
  anger:    'bg-red-100 text-red-800 border-red-200',
  fear:     'bg-purple-100 text-purple-800 border-purple-200',
  disgust:  'bg-green-100 text-green-800 border-green-200',
  surprise: 'bg-orange-100 text-orange-800 border-orange-200',
  neutral:  'bg-slate-100 text-slate-600 border-slate-200',
}

export const EMOTION_EMOJI: Record<string, string> = {
  joy:      '😊',
  sadness:  '😔',
  anger:    '😠',
  fear:     '😨',
  disgust:  '😒',
  surprise: '😲',
  neutral:  '😐',
}

export const EMOTION_LABEL: Record<string, string> = {
  joy:      'Joy',
  sadness:  'Sadness',
  anger:    'Anger',
  fear:     'Fear',
  disgust:  'Disgust',
  surprise: 'Surprise',
  neutral:  'Neutral',
}
```

---

## Data Hooks — src/hooks/

### useAuth.ts
```typescript
import { useEffect } from 'react'
import { useAuthStore } from '@/store/authStore'
import { auth } from '@/lib/firebase'
import { onAuthStateChanged } from 'firebase/auth'
import api from '@/lib/api'

export function useAuth() {
  const { user, isAuthenticated, isLoading, setUser, setLoading, logout } =
    useAuthStore()

  useEffect(() => {
    const unsubscribe = onAuthStateChanged(auth, async (firebaseUser) => {
      if (firebaseUser) {
        try {
          const response = await api.get('/user/profile')
          setUser(response.data)
        } catch {
          setUser(null)
        }
      } else {
        setUser(null)
      }
    })
    return () => unsubscribe()
  }, [setUser])

  return { user, isAuthenticated, isLoading, logout }
}
```

### useLogin.ts
```typescript
import { useMutation } from '@tanstack/react-query'
import { useRouter } from 'next/navigation'
import { signInWithEmailAndPassword, signInWithPopup, GoogleAuthProvider } from 'firebase/auth'
import { auth } from '@/lib/firebase'
import { useAuthStore } from '@/store/authStore'
import api from '@/lib/api'
import type { LoginFormValues } from '@/schemas/loginSchema'
import type { AuthResponse } from '@/types'
import { ROUTES } from '@/constants/routes'

export function useLogin() {
  const router = useRouter()
  const { setUser } = useAuthStore()

  const loginMutation = useMutation({
    mutationFn: async (values: LoginFormValues): Promise<AuthResponse> => {
      // Step 1: Firebase auth
      const credential = await signInWithEmailAndPassword(
        auth, values.email, values.password
      )
      const idToken = await credential.user.getIdToken()

      // Step 2: Exchange Firebase token for NestJS JWT
      const response = await api.post<AuthResponse>('/auth/signin', { idToken })
      return response.data
    },
    onSuccess: (data) => {
      setUser(data.user)
      // Role based redirect
      const redirectMap = {
        PATIENT: ROUTES.JOURNAL,
        THERAPIST: '/therapist/dashboard',
        ADMIN: '/admin/dashboard',
      }
      router.push(redirectMap[data.user.role] ?? ROUTES.HOME)
    },
  })

  const googleLoginMutation = useMutation({
    mutationFn: async (): Promise<AuthResponse> => {
      const provider = new GoogleAuthProvider()
      const credential = await signInWithPopup(auth, provider)
      const idToken = await credential.user.getIdToken()
      const response = await api.post<AuthResponse>('/auth/google/signin', { idToken })
      return response.data
    },
    onSuccess: (data) => {
      setUser(data.user)
      router.push(ROUTES.JOURNAL)
    },
  })

  return { loginMutation, googleLoginMutation }
}
```

### useSignup.ts
```typescript
import { useMutation } from '@tanstack/react-query'
import { useRouter } from 'next/navigation'
import { createUserWithEmailAndPassword, updateProfile } from 'firebase/auth'
import { auth } from '@/lib/firebase'
import { useAuthStore } from '@/store/authStore'
import api from '@/lib/api'
import type { SignupFormValues } from '@/schemas/signupSchema'
import type { AuthResponse } from '@/types'
import { ROUTES } from '@/constants/routes'

export function useSignup() {
  const router = useRouter()
  const { setUser } = useAuthStore()

  return useMutation({
    mutationFn: async (values: SignupFormValues): Promise<AuthResponse> => {
      // Create Firebase user
      const credential = await createUserWithEmailAndPassword(
        auth, values.email, values.password
      )
      await updateProfile(credential.user, { displayName: values.name })
      const idToken = await credential.user.getIdToken()

      // Register in NestJS
      const response = await api.post<AuthResponse>('/auth/signup', {
        idToken,
        name: values.name,
        role: values.role,
      })
      return response.data
    },
    onSuccess: (data) => {
      setUser(data.user)
      router.push(ROUTES.JOURNAL)
    },
  })
}
```

### useJournals.ts
```typescript
import { useQuery } from '@tanstack/react-query'
import api from '@/lib/api'
import type { JournalEntry, PaginatedResponse } from '@/types'

export const journalKeys = {
  all: ['journals'] as const,
  list: () => [...journalKeys.all, 'list'] as const,
  detail: (id: string) => [...journalKeys.all, 'detail', id] as const,
}

export function useJournals() {
  return useQuery({
    queryKey: journalKeys.list(),
    queryFn: async (): Promise<PaginatedResponse<JournalEntry>> => {
      const response = await api.get<PaginatedResponse<JournalEntry>>('/journal/my')
      return response.data
    },
  })
}
```

### useCreateJournal.ts
```typescript
import { useMutation, useQueryClient } from '@tanstack/react-query'
import { useRouter } from 'next/navigation'
import api from '@/lib/api'
import type { CreateJournalDTO, JournalResponse } from '@/types'
import { journalKeys } from './useJournals'
import { ROUTES } from '@/constants/routes'

export function useCreateJournal() {
  const queryClient = useQueryClient()
  const router = useRouter()

  return useMutation({
    mutationFn: async (dto: CreateJournalDTO): Promise<JournalResponse> => {
      const response = await api.post<JournalResponse>('/journal', dto)
      return response.data
    },
    onSuccess: () => {
      // Invalidate journal list so it refetches
      queryClient.invalidateQueries({ queryKey: journalKeys.list() })
      router.push(ROUTES.JOURNAL)
    },
  })
}
```

---

## Root Layout — src/app/layout.tsx

```typescript
import type { Metadata } from 'next'
import { Inter } from 'next/font/google'
import { Providers } from './providers'
import './globals.css'

const inter = Inter({
  subsets: ['latin'],
  variable: '--font-inter',
  display: 'swap',
})

export const metadata: Metadata = {
  title: 'BrainHealth — Mental Health Support for Students',
  description:
    'AI-powered mental health support, CBT exercises, and therapist booking for Pakistani students.',
  keywords: ['mental health', 'CBT', 'therapy', 'Pakistan', 'students'],
  openGraph: {
    title: 'BrainHealth',
    description: 'AI-powered mental health support',
    type: 'website',
  },
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={inter.variable}>
      <body className="bg-slate-50 text-slate-900 antialiased">
        <Providers>{children}</Providers>
      </body>
    </html>
  )
}
```

---

## Providers — src/app/providers.tsx

```typescript
'use client'

import { QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'
import { queryClient } from '@/lib/queryClient'

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>
      {children}
      {process.env.NODE_ENV === 'development' && (
        <ReactQueryDevtools initialIsOpen={false} />
      )}
    </QueryClientProvider>
  )
}
```

---

## Auth Guard — src/components/layout/AuthGuard.tsx

```typescript
'use client'

import { useEffect } from 'react'
import { useRouter } from 'next/navigation'
import { useAuth } from '@/hooks/useAuth'
import { Spinner } from '@/components/ui/Spinner'
import { ROUTES } from '@/constants/routes'

interface AuthGuardProps {
  children: React.ReactNode
  allowedRoles?: string[]
}

export function AuthGuard({ children, allowedRoles }: AuthGuardProps) {
  const { user, isAuthenticated, isLoading } = useAuth()
  const router = useRouter()

  useEffect(() => {
    if (isLoading) return

    if (!isAuthenticated) {
      router.replace(ROUTES.LOGIN)
      return
    }

    if (allowedRoles && user && !allowedRoles.includes(user.role)) {
      router.replace(ROUTES.HOME)
    }
  }, [isAuthenticated, isLoading, user, allowedRoles, router])

  if (isLoading) {
    return (
      <div className="min-h-screen flex items-center justify-center">
        <Spinner size="lg" />
      </div>
    )
  }

  if (!isAuthenticated) return null

  return <>{children}</>
}
```

---

## Navbar — src/components/layout/Navbar.tsx

```typescript
'use client'

import Link from 'next/link'
import Image from 'next/image'
import { useRouter } from 'next/navigation'
import { BookOpen, LogOut, User } from 'lucide-react'
import { useAuth } from '@/hooks/useAuth'
import { signOut } from 'firebase/auth'
import { auth } from '@/lib/firebase'
import { useAuthStore } from '@/store/authStore'
import { ROUTES } from '@/constants/routes'

export function Navbar() {
  const { user, isAuthenticated } = useAuth()
  const { logout } = useAuthStore()
  const router = useRouter()

  const handleLogout = async () => {
    await signOut(auth)
    logout()
    router.push(ROUTES.HOME)
  }

  return (
    <nav className="fixed top-0 left-0 right-0 z-50 bg-white border-b border-slate-100 shadow-sm">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex items-center justify-between h-16">

          {/* Logo */}
          <Link
            href={ROUTES.HOME}
            className="flex items-center gap-2 font-bold text-xl text-blue-600 hover:text-blue-700 transition-colors"
          >
            <div className="w-8 h-8 bg-blue-600 rounded-lg flex items-center justify-center">
              <span className="text-white text-sm font-bold">B</span>
            </div>
            BrainHealth
          </Link>

          {/* Navigation */}
          <div className="flex items-center gap-2">
            {isAuthenticated && user ? (
              <>
                {/* Journal link — only visible when logged in */}
                <Link
                  href={ROUTES.JOURNAL}
                  className="flex items-center gap-2 px-4 py-2 rounded-xl text-slate-600 hover:bg-slate-100 hover:text-slate-900 font-medium transition-all duration-200"
                >
                  <BookOpen className="w-4 h-4" />
                  Journal
                </Link>

                {/* User menu */}
                <div className="flex items-center gap-3 ml-4 pl-4 border-l border-slate-100">
                  <div className="flex items-center gap-2">
                    {user.profileImage ? (
                      <Image
                        src={user.profileImage}
                        alt={user.name}
                        width={32}
                        height={32}
                        className="rounded-full"
                      />
                    ) : (
                      <div className="w-8 h-8 bg-blue-100 rounded-full flex items-center justify-center">
                        <User className="w-4 h-4 text-blue-600" />
                      </div>
                    )}
                    <span className="text-sm font-medium text-slate-700 hidden sm:block">
                      {user.name.split(' ')[0]}
                    </span>
                  </div>

                  <button
                    onClick={handleLogout}
                    className="flex items-center gap-2 px-3 py-2 rounded-xl text-slate-500 hover:bg-red-50 hover:text-red-600 transition-all duration-200"
                    aria-label="Sign out"
                  >
                    <LogOut className="w-4 h-4" />
                    <span className="text-sm font-medium hidden sm:block">
                      Sign out
                    </span>
                  </button>
                </div>
              </>
            ) : (
              <>
                <Link
                  href={ROUTES.LOGIN}
                  className="px-4 py-2 rounded-xl text-slate-600 hover:bg-slate-100 font-medium transition-all duration-200"
                >
                  Sign in
                </Link>
                <Link
                  href={ROUTES.SIGNUP}
                  className="px-4 py-2 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-semibold transition-all duration-200"
                >
                  Get started
                </Link>
              </>
            )}
          </div>
        </div>
      </div>
    </nav>
  )
}
```

---

## Dashboard Layout — src/app/(dashboard)/layout.tsx

```typescript
import { AuthGuard } from '@/components/layout/AuthGuard'
import { Navbar } from '@/components/layout/Navbar'

export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <AuthGuard allowedRoles={['PATIENT', 'THERAPIST', 'ADMIN']}>
      <div className="min-h-screen bg-slate-50">
        <Navbar />
        <main className="pt-16">{children}</main>
      </div>
    </AuthGuard>
  )
}
```

---

## Landing Page — src/app/page.tsx

```typescript
import { Navbar } from '@/components/layout/Navbar'
import { Hero } from '@/components/landing/Hero'
import { HowItWorks } from '@/components/landing/HowItWorks'
import { Features } from '@/components/landing/Features'
import { ForTherapists } from '@/components/landing/ForTherapists'
import { Footer } from '@/components/landing/Footer'

// This page is a Server Component — no 'use client' needed
export default function HomePage() {
  return (
    <>
      <Navbar />
      <main className="pt-16">
        <Hero />
        <HowItWorks />
        <Features />
        <ForTherapists />
      </main>
      <Footer />
    </>
  )
}
```

---

## Hero Component — src/components/landing/Hero.tsx

```typescript
import Link from 'next/link'
import { ArrowRight, Shield, Brain, Heart } from 'lucide-react'
import { ROUTES } from '@/constants/routes'

export function Hero() {
  return (
    <section className="relative min-h-[90vh] flex items-center overflow-hidden">

      {/* Background gradient */}
      <div className="absolute inset-0 bg-gradient-to-br from-blue-600 via-blue-700 to-violet-700" />
      <div className="absolute inset-0 bg-[url('/grid.svg')] opacity-10" />

      <div className="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24">
        <div className="max-w-3xl">

          {/* Tag */}
          <div className="inline-flex items-center gap-2 bg-white/10 backdrop-blur-sm border border-white/20 rounded-full px-4 py-2 mb-8">
            <Brain className="w-4 h-4 text-blue-200" />
            <span className="text-white/90 text-sm font-medium">
              AI-powered mental health support
            </span>
          </div>

          {/* Headline */}
          <h1 className="text-5xl sm:text-6xl lg:text-7xl font-bold text-white leading-tight tracking-tight mb-6">
            Your mental health
            <span className="block text-blue-200">journey starts here</span>
          </h1>

          {/* Subheadline */}
          <p className="text-xl text-blue-100 leading-relaxed mb-10 max-w-2xl">
            AI-powered support, evidence-based CBT exercises, and verified 
            Pakistani therapists — built specifically for students and young adults.
          </p>

          {/* CTAs */}
          <div className="flex flex-col sm:flex-row gap-4">
            <Link
              href={ROUTES.SIGNUP}
              className="inline-flex items-center justify-center gap-2 bg-white text-blue-700 hover:bg-blue-50 px-8 py-4 rounded-xl font-bold text-lg transition-all duration-200 shadow-lg hover:shadow-xl"
            >
              Get started free
              <ArrowRight className="w-5 h-5" />
            </Link>
            <Link
              href="#how-it-works"
              className="inline-flex items-center justify-center gap-2 bg-white/10 backdrop-blur-sm hover:bg-white/20 text-white border border-white/20 px-8 py-4 rounded-xl font-semibold text-lg transition-all duration-200"
            >
              See how it works
            </Link>
          </div>

          {/* Trust indicators */}
          <div className="flex flex-wrap items-center gap-6 mt-12">
            {[
              { icon: Shield, text: 'Private and secure' },
              { icon: Heart, text: 'Clinically informed' },
              { icon: Brain, text: 'AI + human therapists' },
            ].map(({ icon: Icon, text }) => (
              <div key={text} className="flex items-center gap-2 text-blue-100">
                <Icon className="w-4 h-4" />
                <span className="text-sm font-medium">{text}</span>
              </div>
            ))}
          </div>
        </div>
      </div>

      {/* Stats bar */}
      <div className="absolute bottom-0 left-0 right-0 bg-white/10 backdrop-blur-sm border-t border-white/10">
        <div className="max-w-7xl mx-auto px-4 py-4 flex justify-center gap-12 flex-wrap">
          {[
            { value: '500+', label: 'Students helped' },
            { value: '15+', label: 'Verified therapists' },
            { value: '10k+', label: 'CBT sessions completed' },
          ].map(({ value, label }) => (
            <div key={label} className="text-center">
              <div className="text-2xl font-bold text-white">{value}</div>
              <div className="text-sm text-blue-200">{label}</div>
            </div>
          ))}
        </div>
      </div>
    </section>
  )
}
```

---

## How It Works — src/components/landing/HowItWorks.tsx

```typescript
import { UserPlus, ClipboardList, MessageCircle, TrendingUp } from 'lucide-react'

const steps = [
  {
    icon: UserPlus,
    step: '01',
    title: 'Create your account',
    description: 'Sign up in under 2 minutes — no credit card required',
  },
  {
    icon: ClipboardList,
    step: '02',
    title: 'Take a quick assessment',
    description: 'Answer a few clinical questions to help us understand how you feel',
  },
  {
    icon: MessageCircle,
    step: '03',
    title: 'Chat with our AI',
    description: 'Get immediate support and personalized CBT exercise recommendations',
  },
  {
    icon: TrendingUp,
    step: '04',
    title: 'Track your progress',
    description: 'See your mood patterns improve over time with visual insights',
  },
]

export function HowItWorks() {
  return (
    <section id="how-it-works" className="py-24 bg-white">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

        <div className="text-center mb-16">
          <h2 className="text-4xl font-bold text-slate-900 tracking-tight mb-4">
            How BrainHealth works
          </h2>
          <p className="text-lg text-slate-500 max-w-2xl mx-auto">
            From your first session to lasting wellbeing — in four simple steps
          </p>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          {steps.map(({ icon: Icon, step, title, description }) => (
            <div key={step} className="relative">
              {/* Connector line */}
              <div className="hidden lg:block absolute top-8 left-full w-full h-px bg-slate-100 -translate-x-8 z-0" />

              <div className="relative z-10 flex flex-col items-start">
                <div className="flex items-center gap-3 mb-4">
                  <div className="w-16 h-16 bg-blue-50 rounded-2xl flex items-center justify-center">
                    <Icon className="w-8 h-8 text-blue-600" />
                  </div>
                  <span className="text-3xl font-bold text-slate-100">{step}</span>
                </div>
                <h3 className="text-lg font-bold text-slate-900 mb-2">{title}</h3>
                <p className="text-slate-500 leading-relaxed">{description}</p>
              </div>
            </div>
          ))}
        </div>
      </div>
    </section>
  )
}
```

---

## Features — src/components/landing/Features.tsx

```typescript
import {
  MessageCircle, Dumbbell, BarChart2,
  BookOpen, Calendar, Users
} from 'lucide-react'

const features = [
  {
    icon: MessageCircle,
    title: 'AI Chatbot',
    description: 'Talk to our AI trained on mental health data. It detects your emotional state and responds with empathy.',
    color: 'bg-blue-50 text-blue-600',
  },
  {
    icon: Dumbbell,
    title: 'CBT Exercises',
    description: 'Evidence-based Cognitive Behavioral Therapy exercises matched to your specific condition.',
    color: 'bg-violet-50 text-violet-600',
  },
  {
    icon: BarChart2,
    title: 'Mood Tracking',
    description: 'Log your mood daily and see patterns over time with visual charts and weekly insights.',
    color: 'bg-emerald-50 text-emerald-600',
  },
  {
    icon: BookOpen,
    title: 'Digital Journal',
    description: 'Write freely in a safe space. Our AI gently detects your emotional state from your entries.',
    color: 'bg-amber-50 text-amber-600',
  },
  {
    icon: Calendar,
    title: 'Book Therapists',
    description: 'Connect with verified Pakistani therapists for online or in-person sessions.',
    color: 'bg-rose-50 text-rose-600',
  },
  {
    icon: Users,
    title: 'Guardian Reports',
    description: 'Weekly progress summaries sent automatically to your family — keeping loved ones informed.',
    color: 'bg-indigo-50 text-indigo-600',
  },
]

export function Features() {
  return (
    <section className="py-24 bg-slate-50">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="text-center mb-16">
          <h2 className="text-4xl font-bold text-slate-900 tracking-tight mb-4">
            Everything you need
          </h2>
          <p className="text-lg text-slate-500 max-w-2xl mx-auto">
            A complete mental health toolkit in one platform
          </p>
        </div>

        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          {features.map(({ icon: Icon, title, description, color }) => (
            <div
              key={title}
              className="bg-white rounded-2xl border border-slate-100 p-6 hover:shadow-md transition-shadow duration-200"
            >
              <div className={`w-12 h-12 ${color} rounded-xl flex items-center justify-center mb-4`}>
                <Icon className="w-6 h-6" />
              </div>
              <h3 className="text-lg font-bold text-slate-900 mb-2">{title}</h3>
              <p className="text-slate-500 leading-relaxed">{description}</p>
            </div>
          ))}
        </div>
      </div>
    </section>
  )
}
```

---

## Footer — src/components/landing/Footer.tsx

```typescript
import Link from 'next/link'
import { Phone } from 'lucide-react'
import { ROUTES } from '@/constants/routes'

export function Footer() {
  return (
    <footer className="bg-slate-900 text-white">

      {/* Crisis banner */}
      <div className="bg-red-600 py-3">
        <div className="max-w-7xl mx-auto px-4 flex items-center justify-center gap-3">
          <Phone className="w-4 h-4 text-white" />
          <p className="text-white text-sm font-medium">
            If you are in crisis, call Umang helpline:{' '}
            <span className="font-bold text-lg">0317-4288665</span>
            {' '}— Available 24/7
          </p>
        </div>
      </div>

      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
        <div className="flex flex-col md:flex-row justify-between items-center gap-8">

          {/* Logo */}
          <div>
            <div className="font-bold text-xl text-white mb-2">BrainHealth</div>
            <p className="text-slate-400 text-sm max-w-xs">
              AI-powered mental health support for Pakistani students and young adults.
            </p>
          </div>

          {/* Links */}
          <div className="flex gap-8">
            <div className="flex flex-col gap-3">
              <span className="text-slate-400 text-xs uppercase tracking-widest font-semibold">
                Platform
              </span>
              <Link
                href={ROUTES.SIGNUP}
                className="text-slate-300 hover:text-white text-sm transition-colors"
              >
                Get started
              </Link>
              <Link
                href={ROUTES.LOGIN}
                className="text-slate-300 hover:text-white text-sm transition-colors"
              >
                Sign in
              </Link>
            </div>
          </div>
        </div>

        <div className="border-t border-slate-800 mt-8 pt-8 text-center">
          <p className="text-slate-500 text-sm">
            © {new Date().getFullYear()} BrainHealth. All rights reserved.
            This platform is a support tool — not a substitute for professional medical advice.
          </p>
        </div>
      </div>
    </footer>
  )
}
```

---

## Login Page — src/app/(auth)/login/page.tsx

```typescript
import { LoginForm } from '@/components/auth/LoginForm'
import Link from 'next/link'
import { ROUTES } from '@/constants/routes'
import type { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'Sign in — BrainHealth',
}

export default function LoginPage() {
  return (
    <div className="min-h-screen flex">

      {/* Left panel — branding (hidden on mobile) */}
      <div className="hidden lg:flex lg:w-1/2 bg-gradient-to-br from-blue-600 to-violet-700 p-12 flex-col justify-between">
        <Link
          href={ROUTES.HOME}
          className="font-bold text-2xl text-white"
        >
          BrainHealth
        </Link>
        <div>
          <blockquote className="text-3xl font-light text-white leading-relaxed mb-4">
            "Taking care of your mental health is an act of courage, not weakness."
          </blockquote>
          <p className="text-blue-200 text-sm">
            Join thousands of students on their journey to better wellbeing
          </p>
        </div>
        <p className="text-blue-300 text-sm">
          Crisis support: 0317-4288665
        </p>
      </div>

      {/* Right panel — form */}
      <div className="flex-1 flex items-center justify-center p-8 bg-slate-50">
        <div className="w-full max-w-md">
          <div className="text-center mb-8">
            <h1 className="text-3xl font-bold text-slate-900 mb-2">Welcome back</h1>
            <p className="text-slate-500">Sign in to continue your journey</p>
          </div>

          <LoginForm />

          <p className="text-center mt-6 text-sm text-slate-500">
            Do not have an account?{' '}
            <Link
              href={ROUTES.SIGNUP}
              className="text-blue-600 hover:text-blue-700 font-semibold"
            >
              Create one free
            </Link>
          </p>
        </div>
      </div>
    </div>
  )
}
```

---

## Login Form — src/components/auth/LoginForm.tsx

```typescript
'use client'

import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { Eye, EyeOff } from 'lucide-react'
import { useState } from 'react'
import Link from 'next/link'
import { loginSchema, type LoginFormValues } from '@/schemas/loginSchema'
import { useLogin } from '@/hooks/useLogin'
import { GoogleAuthButton } from './GoogleAuthButton'
import { ROUTES } from '@/constants/routes'

export function LoginForm() {
  const [showPassword, setShowPassword] = useState(false)
  const { loginMutation, googleLoginMutation } = useLogin()

  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginFormValues>({
    resolver: zodResolver(loginSchema),
  })

  const onSubmit = (values: LoginFormValues) => {
    loginMutation.mutate(values)
  }

  const errorMessage =
    loginMutation.error?.message ?? googleLoginMutation.error?.message

  return (
    <div className="bg-white rounded-2xl shadow-sm border border-slate-100 p-8">

      {/* Error message */}
      {errorMessage && (
        <div className="bg-red-50 border border-red-200 rounded-xl px-4 py-3 mb-6">
          <p className="text-red-700 text-sm">{errorMessage}</p>
        </div>
      )}

      <form onSubmit={handleSubmit(onSubmit)} noValidate className="space-y-5">

        {/* Email */}
        <div>
          <label
            htmlFor="email"
            className="block text-sm font-medium text-slate-700 mb-1.5"
          >
            Email address
          </label>
          <input
            {...register('email')}
            id="email"
            type="email"
            autoComplete="email"
            placeholder="you@example.com"
            className="w-full border border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none text-slate-900 placeholder:text-slate-400 disabled:bg-slate-50"
            aria-describedby={errors.email ? 'email-error' : undefined}
          />
          {errors.email && (
            <p id="email-error" className="mt-1.5 text-sm text-red-600">
              {errors.email.message}
            </p>
          )}
        </div>

        {/* Password */}
        <div>
          <div className="flex items-center justify-between mb-1.5">
            <label
              htmlFor="password"
              className="block text-sm font-medium text-slate-700"
            >
              Password
            </label>
            <Link
              href={ROUTES.LOGIN}
              className="text-sm text-blue-600 hover:text-blue-700"
            >
              Forgot password?
            </Link>
          </div>
          <div className="relative">
            <input
              {...register('password')}
              id="password"
              type={showPassword ? 'text' : 'password'}
              autoComplete="current-password"
              placeholder="Enter your password"
              className="w-full border border-slate-200 rounded-xl px-4 py-3 pr-12 focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none text-slate-900 placeholder:text-slate-400"
              aria-describedby={errors.password ? 'password-error' : undefined}
            />
            <button
              type="button"
              onClick={() => setShowPassword(!showPassword)}
              className="absolute right-4 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 transition-colors"
              aria-label={showPassword ? 'Hide password' : 'Show password'}
            >
              {showPassword ? <EyeOff className="w-4 h-4" /> : <Eye className="w-4 h-4" />}
            </button>
          </div>
          {errors.password && (
            <p id="password-error" className="mt-1.5 text-sm text-red-600">
              {errors.password.message}
            </p>
          )}
        </div>

        {/* Submit */}
        <button
          type="submit"
          disabled={isSubmitting || loginMutation.isPending}
          className="w-full bg-blue-600 hover:bg-blue-700 text-white py-3 rounded-xl font-semibold transition-all duration-200 disabled:opacity-50 disabled:cursor-not-allowed"
        >
          {loginMutation.isPending ? 'Signing in...' : 'Sign in'}
        </button>
      </form>

      {/* Divider */}
      <div className="relative my-6">
        <div className="absolute inset-0 flex items-center">
          <div className="w-full border-t border-slate-100" />
        </div>
        <div className="relative flex justify-center">
          <span className="bg-white px-4 text-sm text-slate-400">or</span>
        </div>
      </div>

      <GoogleAuthButton
        onClick={() => googleLoginMutation.mutate()}
        isLoading={googleLoginMutation.isPending}
      />
    </div>
  )
}
```

---

## Journal List Page — src/app/(dashboard)/journal/page.tsx

```typescript
import Link from 'next/link'
import { Plus } from 'lucide-react'
import { JournalList } from '@/components/journal/JournalList'
import { ROUTES } from '@/constants/routes'
import type { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'Journal — BrainHealth',
}

export default function JournalPage() {
  return (
    <div className="max-w-4xl mx-auto px-4 sm:px-6 py-8">

      {/* Header */}
      <div className="flex items-center justify-between mb-8">
        <div>
          <h1 className="text-3xl font-bold text-slate-900 tracking-tight">
            Your Journal
          </h1>
          <p className="text-slate-500 mt-1">
            Write freely — our AI gently detects your emotional state
          </p>
        </div>
        <Link
          href={ROUTES.JOURNAL_NEW}
          className="flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-5 py-2.5 rounded-xl font-semibold transition-all duration-200 shadow-sm hover:shadow-md"
        >
          <Plus className="w-4 h-4" />
          New entry
        </Link>
      </div>

      {/* Journal list — data fetched inside with TanStack Query */}
      <JournalList />
    </div>
  )
}
```

---

## Journal List Component — src/components/journal/JournalList.tsx

```typescript
'use client'

import { useJournals } from '@/hooks/useJournals'
import { JournalCard } from './JournalCard'
import { Spinner } from '@/components/ui/Spinner'
import { EmptyState } from '@/components/ui/EmptyState'
import { ErrorMessage } from '@/components/ui/ErrorMessage'
import { BookOpen } from 'lucide-react'
import Link from 'next/link'
import { ROUTES } from '@/constants/routes'

export function JournalList() {
  const { data, isLoading, isError, error } = useJournals()

  if (isLoading) {
    return (
      <div className="flex justify-center py-20">
        <Spinner size="lg" />
      </div>
    )
  }

  if (isError) {
    return <ErrorMessage message={error?.message ?? 'Failed to load journal entries'} />
  }

  if (!data?.data.length) {
    return (
      <EmptyState
        icon={BookOpen}
        title="No journal entries yet"
        description="Start writing — your first entry could be about how you are feeling right now"
        action={
          <Link
            href={ROUTES.JOURNAL_NEW}
            className="inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-xl font-semibold transition-all duration-200"
          >
            Write your first entry
          </Link>
        }
      />
    )
  }

  return (
    <div className="space-y-4">
      {data.data.map((entry) => (
        <JournalCard key={entry.id} entry={entry} />
      ))}
    </div>
  )
}
```

---

## Journal Card — src/components/journal/JournalCard.tsx

```typescript
'use client'

import Link from 'next/link'
import { AlertTriangle, ChevronRight } from 'lucide-react'
import type { JournalEntry } from '@/types'
import { EmotionBadge } from './EmotionBadge'
import { ROUTES } from '@/constants/routes'

interface JournalCardProps {
  entry: JournalEntry
}

export function JournalCard({ entry }: JournalCardProps) {
  const date = new Date(entry.createdAt).toLocaleDateString('en-PK', {
    day: 'numeric',
    month: 'long',
    year: 'numeric',
  })

  const preview = entry.content.slice(0, 120) + (entry.content.length > 120 ? '...' : '')

  return (
    <Link
      href={ROUTES.JOURNAL_DETAIL(entry.id)}
      className="block bg-white rounded-2xl border border-slate-100 p-6 hover:shadow-md hover:border-slate-200 transition-all duration-200 group"
    >
      <div className="flex items-start justify-between gap-4">
        <div className="flex-1 min-w-0">

          {/* Title + Crisis badge */}
          <div className="flex items-center gap-2 mb-2 flex-wrap">
            {entry.title && (
              <h2 className="font-bold text-slate-900 text-lg leading-tight">
                {entry.title}
              </h2>
            )}
            {entry.isCrisis && (
              <span className="inline-flex items-center gap-1 bg-red-100 text-red-700 text-xs font-semibold px-2.5 py-1 rounded-full">
                <AlertTriangle className="w-3 h-3" />
                Crisis flagged
              </span>
            )}
          </div>

          {/* Preview */}
          <p className="text-slate-500 text-sm leading-relaxed mb-3">{preview}</p>

          {/* Meta */}
          <div className="flex items-center gap-3 flex-wrap">
            <span className="text-xs text-slate-400">{date}</span>
            {entry.detectedEmotion && (
              <EmotionBadge emotion={entry.detectedEmotion} score={entry.emotionScore} />
            )}
            {entry.therapistComment && (
              <span className="text-xs bg-blue-50 text-blue-600 px-2.5 py-1 rounded-full font-medium">
                Therapist commented
              </span>
            )}
          </div>
        </div>

        <ChevronRight className="w-5 h-5 text-slate-300 group-hover:text-slate-500 transition-colors flex-shrink-0 mt-1" />
      </div>
    </Link>
  )
}
```

---

## Journal Editor — src/app/(dashboard)/journal/new/page.tsx

```typescript
import { JournalEditor } from '@/components/journal/JournalEditor'
import Link from 'next/link'
import { ArrowLeft } from 'lucide-react'
import { ROUTES } from '@/constants/routes'
import type { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'New Journal Entry — BrainHealth',
}

export default function NewJournalPage() {
  return (
    <div className="max-w-3xl mx-auto px-4 sm:px-6 py-8">
      <div className="mb-6">
        <Link
          href={ROUTES.JOURNAL}
          className="inline-flex items-center gap-2 text-slate-500 hover:text-slate-700 font-medium transition-colors"
        >
          <ArrowLeft className="w-4 h-4" />
          Back to journal
        </Link>
      </div>
      <JournalEditor />
    </div>
  )
}
```

---

## Journal Editor Component — src/components/journal/JournalEditor.tsx

```typescript
'use client'

import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { journalSchema, type JournalFormValues } from '@/schemas/journalSchema'
import { useCreateJournal } from '@/hooks/useCreateJournal'
import { CrisisAlert } from './CrisisAlert'
import { EmotionBadge } from './EmotionBadge'

export function JournalEditor() {
  const createJournal = useCreateJournal()

  const {
    register,
    handleSubmit,
    formState: { errors },
    watch,
  } = useForm<JournalFormValues>({
    resolver: zodResolver(journalSchema),
  })

  const contentLength = watch('content', '').length

  const onSubmit = (values: JournalFormValues) => {
    createJournal.mutate(values)
  }

  const result = createJournal.data?.emotionResult

  return (
    <div>
      <div className="mb-8">
        <h1 className="text-3xl font-bold text-slate-900 tracking-tight mb-1">
          New journal entry
        </h1>
        <p className="text-slate-500">
          Write whatever is on your mind — this is your safe space
        </p>
      </div>

      {/* Emotion result after save */}
      {result && !result.isCrisis && (
        <div className="bg-blue-50 border border-blue-100 rounded-2xl p-4 mb-6 flex items-center gap-3">
          <div>
            <p className="text-sm font-medium text-blue-800 mb-1">Entry saved</p>
            <p className="text-sm text-blue-600">Detected emotion:</p>
          </div>
          <EmotionBadge emotion={result.emotion} score={result.score} />
        </div>
      )}

      {/* Crisis alert */}
      {result?.isCrisis && <CrisisAlert />}

      <form onSubmit={handleSubmit(onSubmit)} noValidate className="space-y-5">

        {/* Title */}
        <div className="bg-white rounded-2xl border border-slate-100 p-6">
          <input
            {...register('title')}
            type="text"
            placeholder="Title (optional)"
            className="w-full text-2xl font-bold text-slate-900 placeholder:text-slate-300 outline-none border-none bg-transparent"
          />
        </div>

        {/* Content */}
        <div className="bg-white rounded-2xl border border-slate-100 p-6">
          <textarea
            {...register('content')}
            placeholder="What is on your mind today? Write freely — there is no right or wrong answer..."
            rows={14}
            className="w-full text-slate-700 placeholder:text-slate-400 outline-none border-none bg-transparent resize-none leading-relaxed text-base"
            aria-describedby={errors.content ? 'content-error' : 'content-count'}
          />
          <div className="flex items-center justify-between mt-3 pt-3 border-t border-slate-50">
            {errors.content ? (
              <p id="content-error" className="text-sm text-red-600">
                {errors.content.message}
              </p>
            ) : (
              <span id="content-count" className="text-xs text-slate-400">
                {contentLength} characters
              </span>
            )}
          </div>
        </div>

        {/* Submit */}
        <div className="flex justify-end">
          <button
            type="submit"
            disabled={createJournal.isPending}
            className="bg-blue-600 hover:bg-blue-700 text-white px-8 py-3 rounded-xl font-semibold transition-all duration-200 disabled:opacity-50 disabled:cursor-not-allowed shadow-sm hover:shadow-md"
          >
            {createJournal.isPending ? 'Saving...' : 'Save entry'}
          </button>
        </div>
      </form>
    </div>
  )
}
```

---

## Crisis Alert — src/components/journal/CrisisAlert.tsx

```typescript
import { AlertTriangle, Phone } from 'lucide-react'

export function CrisisAlert() {
  return (
    <div
      role="alert"
      className="bg-red-50 border-2 border-red-200 rounded-2xl p-6 mb-6"
    >
      <div className="flex items-start gap-3 mb-4">
        <AlertTriangle className="w-5 h-5 text-red-600 flex-shrink-0 mt-0.5" />
        <div>
          <h3 className="font-bold text-red-900 text-lg mb-1">
            We are concerned about you
          </h3>
          <p className="text-red-700 text-sm leading-relaxed">
            It sounds like you may be going through something very serious. 
            You are not alone and you deserve support right now.
          </p>
        </div>
      </div>
      <div className="bg-white rounded-xl p-4 border border-red-100">
        <div className="flex items-center gap-3">
          <Phone className="w-5 h-5 text-red-600" />
          <div>
            <p className="text-xs text-slate-500 font-medium uppercase tracking-wide">
              Umang Helpline Pakistan — 24/7
            </p>
            <p className="text-2xl font-bold text-red-600 tracking-wide">
              0317-4288665
            </p>
          </div>
        </div>
      </div>
    </div>
  )
}
```

---

## UI Primitives — src/components/ui/

### Spinner.tsx
```typescript
import { cn } from '@/lib/utils'

interface SpinnerProps {
  size?: 'sm' | 'md' | 'lg'
  className?: string
}

const sizes = {
  sm: 'w-4 h-4 border-2',
  md: 'w-6 h-6 border-2',
  lg: 'w-10 h-10 border-3',
}

export function Spinner({ size = 'md', className }: SpinnerProps) {
  return (
    <div
      className={cn(
        'rounded-full border-slate-200 border-t-blue-600 animate-spin',
        sizes[size],
        className
      )}
      role="status"
      aria-label="Loading"
    />
  )
}
```

### EmptyState.tsx
```typescript
import { type LucideIcon } from 'lucide-react'

interface EmptyStateProps {
  icon: LucideIcon
  title: string
  description: string
  action?: React.ReactNode
}

export function EmptyState({ icon: Icon, title, description, action }: EmptyStateProps) {
  return (
    <div className="text-center py-20">
      <div className="w-16 h-16 bg-slate-100 rounded-2xl flex items-center justify-center mx-auto mb-4">
        <Icon className="w-8 h-8 text-slate-400" />
      </div>
      <h3 className="text-lg font-bold text-slate-900 mb-2">{title}</h3>
      <p className="text-slate-500 text-sm max-w-sm mx-auto mb-6">{description}</p>
      {action}
    </div>
  )
}
```

### ErrorMessage.tsx
```typescript
import { AlertCircle } from 'lucide-react'

export function ErrorMessage({ message }: { message: string }) {
  return (
    <div
      role="alert"
      className="flex items-center gap-3 bg-red-50 border border-red-200 rounded-xl px-4 py-3"
    >
      <AlertCircle className="w-4 h-4 text-red-600 flex-shrink-0" />
      <p className="text-sm text-red-700">{message}</p>
    </div>
  )
}
```

---

## .env.local
```env
NEXT_PUBLIC_API_URL=http://localhost:8001
NEXT_PUBLIC_FIREBASE_API_KEY=your_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
```

---

## Installation Commands
```bash
npx create-next-app@latest brainhealth-frontend \
  --typescript --tailwind --app --src-dir --import-alias "@/*"

cd brainhealth-frontend

npm install \
  @tanstack/react-query \
  @tanstack/react-query-devtools \
  react-hook-form \
  @hookform/resolvers \
  zod \
  zustand \
  axios \
  firebase \
  lucide-react

npm run dev
```

---

## What to Say to Cursor

Paste this entire prompt and say:

> "Follow this prompt exactly. Build in this order: types → schemas → store → lib files → constants → ui components → layout components → landing page → auth pages → journal pages. Use the exact code patterns shown. Never use anchor tags. Never use img tags. Always use Next Link and Next Image. Use TanStack Query for all data fetching. Use React Hook Form with Zod for all forms. Tell me when each group is complete before moving on."
