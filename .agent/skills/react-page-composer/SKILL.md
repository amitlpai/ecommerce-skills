---
name: react-page-composer
description: Page composition and routing patterns for workshop-health-client-app — assembles pages under src/pages/ from existing atomic-design components (atoms/molecules/organisms), wires React Router routes, applies templates (AuthLayout/AppShell/PublicShell), and handles the four required page states (loading/error/empty/forbidden). Use when building pages, adding routes, or wiring lazy-loading and route guards (AuthGuard/RoleGuard).
---

# React Page Composer Skill

## Overview

This skill provides patterns and conventions for composing full pages in the healthcare workshop application using React 19 + TypeScript + React Router. It integrates with the Apple Healthcare Design System to create cohesive, accessible, and professional medical user interfaces.

## Capabilities

- **Page Architecture**: Complete page composition patterns using templates and components
- **Apple Healthcare Design Integration**: Page-level layouts following Apple's design principles
- **Medical Workflow Optimization**: Page patterns optimized for healthcare user flows
- **Routing & Navigation**: React Router patterns for medical applications
- **Error & Loading States**: Comprehensive state management for medical data
- **Accessibility Compliance**: WCAG 2.1 AA compliant page structures

## Page composition rules (enforced)

Pages are the **only** place that may call data hooks from `src/hooks/`. They are **not** allowed to define new components inline beyond a tiny presentational helper. These rules keep the atomic-design dependency direction intact end-to-end.

### A page MUST

1. **Pick a template** to render in (`AppShell`, `AuthLayout`, `PublicShell`). Pages do not own layout chrome.
2. **Set route metadata** (title, description) via the project's helmet/metadata setup.
3. **Compose existing organisms.** If an organism doesn't exist yet, **stop** and request it from `ui-component-builder` — do not inline-create.
4. **Cover all four required states** for any data region:
   - `loading` → `<Suspense fallback={<Skeleton/>}>`
   - `error` → `<ErrorBoundary fallback={...}>`
   - `empty` → render a meaningful empty state, never a blank page
   - `forbidden` → render `<Forbidden/>`, not a silent redirect
5. **Fetch data only via hooks** from `src/hooks/`. Never import `axios`/`fetch` from a page.

### A page MUST NOT

- ❌ Inline-define a component that's >20 lines or reusable. Extract to the appropriate tier in `components/`.
- ❌ Reach into `services/api/` directly. Hooks only.
- ❌ Hold business state outside view-state (form expansion, tab selection). Real state belongs in hooks/context.
- ❌ Use `<a>` for in-app navigation. Use React Router's `<Link>` / `<NavLink>`.
- ❌ Hardcode role names. Import from `src/constants/roles.ts`.
- ❌ Skip lazy-loading. Every page is `React.lazy()`ed in `src/routes.tsx` to keep the bundle small.

### Atomic-design dependency direction at the page layer

```
Page → Template → Organism → Molecule → Atom
   ↘ Hook → API client → Generated OpenAPI types
```

Imports may only go **left-to-right**. A template that imports from a page, or an organism that imports from a template, is a bug.

## Page Architecture

### File Structure

```
src/pages/
├── auth/
│   ├── LoginPage.tsx
│   └── RegisterPage.tsx
├── appointments/
│   ├── AppointmentsListPage.tsx
│   ├── AppointmentDetailsPage.tsx
│   └── BookAppointmentPage.tsx
├── patients/
│   ├── PatientListPage.tsx
│   ├── PatientDetailsPage.tsx
│   └── PatientFormPage.tsx
├── profile/
│   └── ProfilePage.tsx
├── dashboard/
│   ├── PatientDashboardPage.tsx
│   └── ProviderDashboardPage.tsx
└── NotFoundPage.tsx

src/components/templates/
├── AuthLayout.tsx           ← Centered card for login/register
├── AppShell.tsx             ← Main app layout with navigation
├── PublicShell.tsx          ← Public/marketing pages
└── MedicalShell.tsx         ← Specialized layout for medical workflows
```

### Page Template Pattern

```tsx
// src/pages/appointments/AppointmentsListPage.tsx
import { Suspense } from 'react';
import { AppShell } from '@/components/templates/AppShell';
import { AppointmentsList } from '@/components/organisms/AppointmentsList';
import { ErrorBoundary } from '@/components/atoms/ErrorBoundary';
import { ListSkeleton } from '@/components/atoms/Skeleton';
import { useAppointments } from '@/hooks/useAppointments';

export default function AppointmentsListPage() {
  return (
    <AppShell title="Appointments">
      {/* Apple healthcare design: clean section spacing */}
      <div className="px-medical-lg py-medical-section max-w-7xl mx-auto">
        <div className="mb-medical-xl">
          <h1 className="text-medical-hero font-sf-pro-display font-semibold text-ink-medical mb-medical-sm">
            Your Appointments
          </h1>
          <p className="text-medical-body font-sf-pro-text text-medical-muted">
            Manage and view your upcoming medical appointments
          </p>
        </div>
        
        <ErrorBoundary fallback={<AppointmentsErrorState />}>
          <Suspense fallback={<ListSkeleton rows={5} />}>
            <AppointmentsListContent />
          </Suspense>
        </ErrorBoundary>
      </div>
    </AppShell>
  );
}

function AppointmentsListContent() {
  const { data, refetch } = useAppointments({ scope: 'mine' });
  return <AppointmentsList items={data} onChange={refetch} />;
}

function AppointmentsErrorState() {
  return (
    <div className="bg-red-50 border border-border-critical rounded-lg p-medical-lg">
      <p role="alert" className="text-medical-body font-sf-pro-text text-text-critical">
        We couldn't load your appointments. Please try again.
      </p>
    </div>
  );
}
```

### Medical Dashboard Pattern

```tsx
// src/pages/dashboard/PatientDashboardPage.tsx
import { Suspense } from 'react';
import { AppShell } from '@/components/templates/AppShell';
import { DashboardGrid } from '@/components/organisms/DashboardGrid';
import { UpcomingAppointments } from '@/components/organisms/UpcomingAppointments';
import { VitalSigns } from '@/components/organisms/VitalSigns';
import { MedicalAlerts } from '@/components/organisms/MedicalAlerts';
import { ErrorBoundary } from '@/components/atoms/ErrorBoundary';
import { DashboardSkeleton } from '@/components/atoms/Skeleton';

export default function PatientDashboardPage() {
  return (
    <AppShell title="Dashboard">
      <div className="px-medical-lg py-medical-section max-w-7xl mx-auto">
        {/* Apple design: clean hero section */}
        <div className="mb-medical-section">
          <h1 className="text-medical-hero font-sf-pro-display font-semibold text-ink-medical mb-medical-sm">
            Your Health Dashboard
          </h1>
          <p className="text-medical-body font-sf-pro-text text-medical-muted">
            Overview of your health information and upcoming care
          </p>
        </div>

        {/* Medical alerts - highest priority */}
        <ErrorBoundary fallback={<AlertsErrorState />}>
          <Suspense fallback={<div className="h-16 bg-canvas-parchment rounded-lg animate-pulse" />}>
            <MedicalAlerts />
          </Suspense>
        </ErrorBoundary>

        {/* Dashboard grid - Apple-style minimal layout */}
        <div className="grid grid-cols-1 lg:grid-cols-3 gap-medical-lg mt-medical-xl">
          {/* Primary column - appointments */}
          <div className="lg:col-span-2">
            <ErrorBoundary fallback={<AppointmentsErrorState />}>
              <Suspense fallback={<DashboardSkeleton variant="appointments" />}>
                <UpcomingAppointments />
              </Suspense>
            </ErrorBoundary>
          </div>

          {/* Secondary column - vital signs */}
          <div>
            <ErrorBoundary fallback={<VitalsErrorState />}>
              <Suspense fallback={<DashboardSkeleton variant="vitals" />}>
                <VitalSigns />
              </Suspense>
            </ErrorBoundary>
          </div>
        </div>
      </div>
    </AppShell>
  );
}
```

### Medical Form Page Pattern

```tsx
// src/pages/appointments/BookAppointmentPage.tsx
import { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { AppShell } from '@/components/templates/AppShell';
import { AppointmentForm } from '@/components/organisms/AppointmentForm';
import { Button } from '@/components/atoms/Button';
import { useBookAppointment } from '@/hooks/useBookAppointment';
import { toast } from '@/utils/toast';

export default function BookAppointmentPage() {
  const navigate = useNavigate();
  const { mutate: bookAppointment, isLoading } = useBookAppointment();
  const [formData, setFormData] = useState(null);

  const handleSubmit = async (data: AppointmentFormData) => {
    try {
      await bookAppointment(data);
      toast.success('Appointment booked successfully!');
      navigate('/appointments');
    } catch (error) {
      toast.error('Failed to book appointment. Please try again.');
    }
  };

  return (
    <AppShell title="Book Appointment">
      <div className="px-medical-lg py-medical-section max-w-3xl mx-auto">
        {/* Apple design: clear form header */}
        <div className="mb-medical-xl">
          <div className="flex items-center gap-medical-md mb-medical-sm">
            <Button 
              variant="ghost" 
              size="sm" 
              onClick={() => navigate('/appointments')}
              className="text-primary hover:text-blue-700"
            >
              ← Back to Appointments
            </Button>
          </div>
          
          <h1 className="text-medical-hero font-sf-pro-display font-semibold text-ink-medical mb-medical-sm">
            Book New Appointment
          </h1>
          <p className="text-medical-body font-sf-pro-text text-medical-muted">
            Schedule your appointment with a healthcare provider
          </p>
        </div>

        {/* Apple design: clean form layout */}
        <div className="bg-surface-medical rounded-lg border border-divider-medical p-medical-xl">
          <AppointmentForm 
            onSubmit={handleSubmit}
            isLoading={isLoading}
            initialData={formData}
          />
        </div>
      </div>
    </AppShell>
  );
}
```

## Template Components

### AppShell Template

```tsx
// src/components/templates/AppShell.tsx
import { type ReactNode } from 'react';
import { Outlet } from 'react-router-dom';
import { GlobalNavigation } from '@/components/organisms/GlobalNavigation';
import { MedicalNavigation } from '@/components/organisms/MedicalNavigation';
import { useAuth } from '@/hooks/useAuth';
import { Navigate } from 'react-router-dom';

export type AppShellProps = {
  children?: ReactNode;
  title?: string;
  subtitle?: string;
  actions?: ReactNode;
};

export function AppShell({ children, title, subtitle, actions }: AppShellProps) {
  const { user, isAuthenticated } = useAuth();

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return (
    <div className="min-h-screen bg-canvas">
      {/* Apple design: minimal global navigation */}
      <GlobalNavigation user={user} />
      
      {/* Medical context navigation */}
      <MedicalNavigation />
      
      {/* Main content area */}
      <main className="pt-16"> {/* Account for fixed navigation */}
        {children || <Outlet />}
      </main>
    </div>
  );
}
```

### AuthLayout Template

```tsx
// src/components/templates/AuthLayout.tsx
import { type ReactNode } from 'react';
import { Link } from 'react-router-dom';

export type AuthLayoutProps = {
  children: ReactNode;
  title: string;
  subtitle?: string;
  footerText?: string;
  footerLink?: { text: string; to: string };
};

export function AuthLayout({ 
  children, 
  title, 
  subtitle, 
  footerText, 
  footerLink 
}: AuthLayoutProps) {
  return (
    <div className="min-h-screen bg-canvas-parchment flex items-center justify-center px-medical-lg">
      <div className="w-full max-w-md">
        {/* Apple design: clean auth card */}
        <div className="bg-canvas rounded-lg border border-divider-medical p-medical-xl shadow-medical-card">
          <div className="text-center mb-medical-xl">
            <h1 className="text-medical-title font-sf-pro-display font-semibold text-ink-medical mb-medical-sm">
              {title}
            </h1>
            {subtitle && (
              <p className="text-medical-body font-sf-pro-text text-medical-muted">
                {subtitle}
              </p>
            )}
          </div>
          
          {children}
        </div>
        
        {/* Footer link */}
        {footerText && footerLink && (
          <p className="text-center mt-medical-lg text-medical-caption font-sf-pro-text text-medical-muted">
            {footerText}{' '}
            <Link 
              to={footerLink.to} 
              className="text-primary hover:text-blue-700 font-medium"
            >
              {footerLink.text}
            </Link>
          </p>
        )}
      </div>
    </div>
  );
}
```

## Routing Patterns

### Route Configuration

```tsx
// src/routes.tsx
import { lazy, Suspense } from 'react';
import { createBrowserRouter, type RouteObject } from 'react-router-dom';
import { AppShell } from '@/components/templates/AppShell';
import { AuthLayout } from '@/components/templates/AuthLayout';
import { PageSkeleton } from '@/components/atoms/Skeleton';
import { AuthGuard } from '@/components/guards/AuthGuard';
import { RoleGuard } from '@/components/guards/RoleGuard';

// Lazy load pages for optimal performance
const LoginPage = lazy(() => import('@/pages/auth/LoginPage'));
const DashboardPage = lazy(() => import('@/pages/dashboard/PatientDashboardPage'));
const AppointmentsListPage = lazy(() => import('@/pages/appointments/AppointmentsListPage'));
const BookAppointmentPage = lazy(() => import('@/pages/appointments/BookAppointmentPage'));

const routes: RouteObject[] = [
  // Public routes
  {
    path: '/login',
    element: (
      <Suspense fallback={<PageSkeleton />}>
        <LoginPage />
      </Suspense>
    ),
  },
  
  // Authenticated routes
  {
    path: '/',
    element: <AuthGuard><AppShell /></AuthGuard>,
    children: [
      {
        index: true,
        element: (
          <Suspense fallback={<PageSkeleton />}>
            <DashboardPage />
          </Suspense>
        ),
      },
      
      // Appointments
      {
        path: 'appointments',
        children: [
          {
            index: true,
            element: (
              <Suspense fallback={<PageSkeleton />}>
                <AppointmentsListPage />
              </Suspense>
            ),
          },
          {
            path: 'new',
            element: (
              <Suspense fallback={<PageSkeleton />}>
                <BookAppointmentPage />
              </Suspense>
            ),
          },
        ],
      },
      
      // Provider-only routes
      {
        path: 'patients',
        element: <RoleGuard roles={['MEDICAL_PROFESSIONAL']} />,
        children: [
          // Patient management routes
        ],
      },
    ],
  },
];

export const router = createBrowserRouter(routes);
```

## Error and Loading States

### Loading States

```tsx
// Apple-inspired loading skeletons
export function PageSkeleton() {
  return (
    <div className="px-medical-lg py-medical-section max-w-7xl mx-auto">
      {/* Hero section skeleton */}
      <div className="mb-medical-xl">
        <div className="h-12 bg-canvas-parchment rounded-md mb-medical-sm animate-pulse" />
        <div className="h-6 bg-canvas-parchment rounded-md w-2/3 animate-pulse" />
      </div>
      
      {/* Content skeleton */}
      <div className="space-y-medical-lg">
        {Array.from({ length: 3 }).map((_, i) => (
          <div key={i} className="h-32 bg-canvas-parchment rounded-lg animate-pulse" />
        ))}
      </div>
    </div>
  );
}
```

### Error States

```tsx
// Medical-appropriate error boundaries
export function MedicalErrorBoundary({ children, fallback }: ErrorBoundaryProps) {
  return (
    <ErrorBoundary
      fallback={fallback || (
        <div className="bg-red-50 border border-border-critical rounded-lg p-medical-lg text-center">
          <h3 className="text-medical-subtitle font-sf-pro-display font-semibold text-text-critical mb-medical-sm">
            Unable to Load Medical Information
          </h3>
          <p className="text-medical-body font-sf-pro-text text-ink-medical mb-medical-md">
            We're experiencing technical difficulties. Please try again or contact support if the problem persists.
          </p>
          <Button variant="critical" onClick={() => window.location.reload()}>
            Retry
          </Button>
        </div>
      )}
    >
      {children}
    </ErrorBoundary>
  );
}
```

## Medical Workflow Patterns

### Multi-Step Medical Forms

```tsx
// Pattern for complex medical workflows
export function MultiStepMedicalForm({ steps, onComplete }: MultiStepFormProps) {
  const [currentStep, setCurrentStep] = useState(0);
  const [formData, setFormData] = useState({});

  return (
    <div className="max-w-4xl mx-auto">
      {/* Apple design: clean progress indicator */}
      <div className="mb-medical-xl">
        <div className="flex items-center justify-between mb-medical-md">
          {steps.map((step, index) => (
            <div key={step.id} className="flex items-center">
              <div className={clsx(
                'w-8 h-8 rounded-full flex items-center justify-center text-sm font-medium',
                index <= currentStep 
                  ? 'bg-primary text-white' 
                  : 'bg-canvas-parchment text-medical-muted'
              )}>
                {index + 1}
              </div>
              {index < steps.length - 1 && (
                <div className={clsx(
                  'h-0.5 w-16 mx-2',
                  index < currentStep ? 'bg-primary' : 'bg-canvas-parchment'
                )} />
              )}
            </div>
          ))}
        </div>
        
        <h2 className="text-medical-title font-sf-pro-display font-semibold text-ink-medical">
          {steps[currentStep].title}
        </h2>
        <p className="text-medical-body font-sf-pro-text text-medical-muted">
          {steps[currentStep].description}
        </p>
      </div>

      {/* Step content */}
      <div className="bg-surface-medical rounded-lg border border-divider-medical p-medical-xl">
        {steps[currentStep].component}
      </div>
    </div>
  );
}
```

## Accessibility Features

### Page-Level Accessibility

```tsx
// Accessible page structure
export function AccessiblePage({ title, children }: AccessiblePageProps) {
  useEffect(() => {
    // Set page title for screen readers
    document.title = `${title} - Healthcare App`;
    
    // Announce page changes to screen readers
    const announcement = document.createElement('div');
    announcement.setAttribute('aria-live', 'polite');
    announcement.setAttribute('aria-atomic', 'true');
    announcement.className = 'sr-only';
    announcement.textContent = `Navigated to ${title} page`;
    
    document.body.appendChild(announcement);
    
    return () => {
      document.body.removeChild(announcement);
    };
  }, [title]);

  return (
    <div role="main" aria-labelledby="page-title">
      <h1 id="page-title" className="sr-only">{title}</h1>
      {children}
    </div>
  );
}
```

## Best Practices

1. **Use Apple healthcare design tokens** consistently across all pages
2. **Implement proper loading states** to prevent layout shift
3. **Handle all error scenarios** with appropriate medical context
4. **Ensure keyboard navigation** works throughout medical workflows
5. **Test with screen readers** for accessibility compliance
6. **Optimize for mobile** healthcare environments
7. **Maintain professional aesthetic** appropriate for medical contexts
8. **Use semantic HTML** for better accessibility and SEO

---

*This skill ensures page composition follows Apple's design excellence while meeting the specific workflow and accessibility needs of healthcare applications.*