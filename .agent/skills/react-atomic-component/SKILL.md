---
name: react-atomic-component
description: React 19 + TypeScript + Tailwind component patterns for workshop-health-client-app, strictly following atomic design (atoms → molecules → organisms). Use when creating Button/Input/Spinner/Avatar (atoms), FormField/Card/Modal/Toast (molecules), or AppointmentCard/PatientProfileForm/NavigationBar (organisms). Enforces the project's atomic-design dependency rules, Apple Healthcare Design tokens, WCAG 2.1 AA accessibility, and the 44px touch-target minimum.
---

# React Atomic Component Skill

## Overview

This skill implements React 19 + TypeScript + TailwindCSS component patterns following atomic design principles, specifically adapted for the healthcare workshop application. It integrates with the Apple Healthcare Design System to ensure consistent, accessible, and professional medical UI components.

## Capabilities

- **Atomic Design Implementation**: Proper component hierarchy (atoms → molecules → organisms)
- **Apple Healthcare Design Integration**: Uses design tokens and patterns from the apple-healthcare-design skill
- **TypeScript Best Practices**: Comprehensive type safety and prop interfaces
- **Accessibility Compliance**: WCAG 2.1 AA standards for healthcare applications
- **Medical UI Patterns**: Healthcare-specific component patterns and interactions

## Atomic Design Rules (project-specific, enforced)

Atomic design isn't a vibe — it's a **dependency rule** and a **composition rule**. In this codebase:

### Tier definitions

| Tier | What it is | Examples here | May import from |
|---|---|---|---|
| **Atom** | Single, indivisible UI primitive. No business knowledge. | `Button`, `Input`, `Label`, `Spinner`, `Icon`, `Badge`, `Avatar`, `ErrorBoundary`, `Skeleton` | Nothing in `components/` (only `utils/`, design tokens) |
| **Molecule** | 2+ atoms wired with **shared local state** (e.g. label + input + error). Still domain-agnostic. | `FormField`, `Card`, `Modal`, `Tabs`, `Tooltip`, `Pagination`, `Toast`, `DateRangePicker` | `atoms/` only |
| **Organism** | Domain-aware composition of molecules + atoms. Receives data via props — does not fetch. | `AppointmentCard`, `PatientProfileForm`, `MedicalProList`, `NavigationBar`, `VitalSigns` | `atoms/`, `molecules/` |
| **Template** | Page-level layout shell. Composes organisms + slots. | `AuthLayout`, `AppShell`, `PublicShell` | All lower tiers |
| **Page** | Route entry — built from templates + organisms + hooks. | `AppointmentsListPage`, `BookAppointmentPage` | All lower tiers + `hooks/` |

### The five non-negotiable rules

1. **Strict dependency direction.** A lower tier may never import from a higher tier. An atom that imports from `molecules/` is a design bug — split it.
2. **No business logic below organisms.** An atom doesn't know what an "appointment" is. If `Button` mentions appointments, you've leaked domain into a primitive.
3. **No data fetching below pages.** Atoms, molecules, and organisms receive data via props. Only **pages** call hooks from `src/hooks/` (which themselves wrap the typed clients from `api-integrator`).
4. **No global state below organisms.** Atoms and molecules read only from props or local React state. Organisms may read context if the context is explicitly passed to them via a template — never via a global hook reach-out.
5. **Pick the lowest tier that works.** A `Button` is **always** an atom. An `AppointmentCard` is an organism because it composes molecules. If you can solve it at a lower tier, do.

### How to decide which tier a new component belongs to

```
Does it have any patient/appointment/medical-pro domain knowledge?
├── Yes → ORGANISM (or template/page if it composes organisms)
└── No → Does it wrap 2+ atoms with shared state?
        ├── Yes → MOLECULE
        └── No  → ATOM
```

### Anti-patterns that have happened in this codebase

| Smell | What it means | Fix |
|---|---|---|
| Atom imports from `pages/` or `services/` | Backwards dependency | Move the helper to `utils/` or invert the dependency |
| Molecule fetches via `useQuery` | Data fetching below organism tier | Lift the hook to the page; pass results down as props |
| Organism hard-codes copy like "Book appointment" | Future i18n blocker | Accept copy via props (or `t()` once i18n is wired) |
| New atom defined inline in a page | Bypasses the design system | Extract to `atoms/` with a typed prop interface |
| `min-h-[44px]` missing on an interactive atom | A11y / touch-target regression | Add it; assert via test |

## File Structure

```
src/components/
├── atoms/          ← Button, Input, Label, Spinner, Icon, Badge, Avatar, ErrorBoundary, Skeleton
├── molecules/      ← FormField, Card, Modal, Tabs, Tooltip, Pagination, Toast, DateRangePicker
├── organisms/      ← AppointmentCard, PatientProfileForm, MedicalProList, NavigationBar, VitalSigns
└── templates/      ← AuthLayout, AppShell, PublicShell
```

### Component Template (Atoms)

```tsx
// src/components/atoms/Button/Button.tsx
import { forwardRef, type ButtonHTMLAttributes } from 'react';
import clsx from 'clsx';

export type ButtonVariant = 'primary' | 'secondary' | 'ghost' | 'critical' | 'success';
export type ButtonSize = 'sm' | 'md' | 'lg';

export type ButtonProps = ButtonHTMLAttributes<HTMLButtonElement> & {
  variant?: ButtonVariant;
  size?: ButtonSize;
  isLoading?: boolean;
};

// Apple Healthcare Design System Integration
const variantClasses: Record<ButtonVariant, string> = {
  primary: 'bg-primary text-white hover:bg-blue-700 focus-visible:ring-primary-focus active:scale-95',
  secondary: 'bg-transparent text-primary border border-primary hover:bg-primary hover:text-white focus-visible:ring-primary-focus active:scale-95',
  ghost: 'bg-surface-medical text-ink-medical hover:bg-canvas-parchment focus-visible:ring-primary-focus active:scale-95',
  critical: 'bg-medical-error text-white hover:bg-red-700 focus-visible:ring-medical-error active:scale-95',
  success: 'bg-medical-success text-white hover:bg-green-700 focus-visible:ring-medical-success active:scale-95',
};

const sizeClasses: Record<ButtonSize, string> = {
  sm: 'h-9 px-3 text-sm font-sf-pro-text',
  md: 'h-11 px-6 text-medical-body font-sf-pro-text font-semibold min-h-[44px]', // 44px — accessible tap target
  lg: 'h-12 px-8 text-lg font-sf-pro-text font-semibold',
};

export const Button = forwardRef<HTMLButtonElement, ButtonProps>(function Button(
  { variant = 'primary', size = 'md', isLoading, disabled, className, children, ...rest },
  ref,
) {
  return (
    <button
      ref={ref}
      disabled={disabled ?? isLoading}
      aria-busy={isLoading || undefined}
      className={clsx(
        'inline-flex items-center justify-center gap-2 rounded-md font-medium transition-all duration-200',
        'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2',
        'disabled:opacity-50 disabled:cursor-not-allowed',
        variantClasses[variant],
        sizeClasses[size],
        className,
      )}
      {...rest}
    >
      {isLoading ? <Spinner aria-hidden /> : null}
      {children}
    </button>
  );
});
```

### Medical Input Component

```tsx
// src/components/atoms/Input/Input.tsx
import { forwardRef, type InputHTMLAttributes } from 'react';
import clsx from 'clsx';

export type InputVariant = 'default' | 'error' | 'success';
export type InputSize = 'sm' | 'md' | 'lg';

export type InputProps = InputHTMLAttributes<HTMLInputElement> & {
  variant?: InputVariant;
  size?: InputSize;
  label?: string;
  error?: string;
  helpText?: string;
};

const variantClasses: Record<InputVariant, string> = {
  default: 'border-border-form focus:border-primary focus:ring-primary',
  error: 'border-border-critical focus:border-medical-error focus:ring-medical-error',
  success: 'border-medical-success focus:border-medical-success focus:ring-medical-success',
};

const sizeClasses: Record<InputSize, string> = {
  sm: 'h-9 px-3 text-sm',
  md: 'h-11 px-4 text-medical-body min-h-[44px]', // Accessibility requirement
  lg: 'h-12 px-4 text-lg',
};

export const Input = forwardRef<HTMLInputElement, InputProps>(function Input(
  { variant = 'default', size = 'md', label, error, helpText, className, id, ...rest },
  ref,
) {
  const inputId = id || `input-${Math.random().toString(36).substr(2, 9)}`;
  const errorId = error ? `${inputId}-error` : undefined;
  const helpId = helpText ? `${inputId}-help` : undefined;

  return (
    <div className="space-y-1">
      {label && (
        <label 
          htmlFor={inputId} 
          className="block text-data-label font-sf-pro-text font-medium text-ink-medical"
        >
          {label}
        </label>
      )}
      
      <input
        ref={ref}
        id={inputId}
        aria-invalid={variant === 'error' || undefined}
        aria-describedby={clsx(errorId, helpId).trim() || undefined}
        className={clsx(
          'w-full rounded-md border bg-canvas font-sf-pro-text text-ink-medical',
          'placeholder:text-medical-muted',
          'focus:outline-none focus:ring-2 focus:ring-offset-0',
          'disabled:bg-canvas-parchment disabled:text-medical-muted disabled:cursor-not-allowed',
          variantClasses[variant],
          sizeClasses[size],
          className,
        )}
        {...rest}
      />
      
      {error && (
        <p id={errorId} role="alert" className="text-medical-caption text-text-critical">
          {error}
        </p>
      )}
      
      {helpText && !error && (
        <p id={helpId} className="text-medical-caption text-medical-muted">
          {helpText}
        </p>
      )}
    </div>
  );
});
```

### Medical Card Component

```tsx
// src/components/molecules/Card/Card.tsx
import { type ReactNode } from 'react';
import clsx from 'clsx';

export type CardVariant = 'default' | 'critical' | 'success' | 'info';

export type CardProps = {
  children: ReactNode;
  variant?: CardVariant;
  title?: string;
  subtitle?: string;
  actions?: ReactNode;
  className?: string;
};

const variantClasses: Record<CardVariant, string> = {
  default: 'bg-surface-medical border-divider-medical',
  critical: 'bg-red-50 border-border-critical',
  success: 'bg-green-50 border-medical-success',
  info: 'bg-blue-50 border-medical-info',
};

export function Card({ 
  children, 
  variant = 'default', 
  title, 
  subtitle, 
  actions, 
  className 
}: CardProps) {
  return (
    <div className={clsx(
      'rounded-lg border p-medical-card',
      'shadow-medical-card', // Minimal elevation following Apple's philosophy
      variantClasses[variant],
      className
    )}>
      {(title || subtitle || actions) && (
        <div className="flex items-start justify-between mb-medical-md">
          <div>
            {title && (
              <h3 className="text-medical-title font-sf-pro-display font-semibold text-ink-medical">
                {title}
              </h3>
            )}
            {subtitle && (
              <p className="text-medical-body font-sf-pro-text text-medical-muted mt-1">
                {subtitle}
              </p>
            )}
          </div>
          {actions && (
            <div className="flex items-center gap-2 ml-4">
              {actions}
            </div>
          )}
        </div>
      )}
      
      <div className="text-medical-body font-sf-pro-text text-ink-medical">
        {children}
      </div>
    </div>
  );
}
```

## Healthcare-Specific Patterns

### Medical Data Display

```tsx
// Medical vital signs display component
export function VitalSign({ label, value, unit, status }: VitalSignProps) {
  const statusColors = {
    normal: 'text-medical-success',
    warning: 'text-medical-warning',
    critical: 'text-text-critical'
  };

  return (
    <div className="text-center p-medical-md">
      <p className="text-data-label font-sf-pro-text font-medium text-medical-muted mb-1">
        {label}
      </p>
      <p className={clsx(
        'text-data-value font-sf-pro-text font-semibold',
        statusColors[status]
      )}>
        {value} <span className="text-medical-caption">{unit}</span>
      </p>
    </div>
  );
}
```

### Medical Form Field

```tsx
// Enhanced form field for medical data
export function MedicalFormField({ 
  label, 
  required, 
  critical, 
  children, 
  error, 
  helpText 
}: MedicalFormFieldProps) {
  return (
    <div className={clsx(
      'space-y-2',
      critical && 'p-medical-sm bg-red-50 border border-border-critical rounded-md'
    )}>
      <label className={clsx(
        'block text-data-label font-sf-pro-text font-medium',
        critical ? 'text-text-critical' : 'text-ink-medical'
      )}>
        {label}
        {required && <span className="text-medical-error ml-1">*</span>}
        {critical && <span className="text-text-critical ml-2 text-xs">(Critical)</span>}
      </label>
      
      {children}
      
      {error && (
        <p role="alert" className="text-medical-caption text-text-critical">
          {error}
        </p>
      )}
      
      {helpText && !error && (
        <p className="text-medical-caption text-medical-muted">
          {helpText}
        </p>
      )}
    </div>
  );
}
```

## Accessibility Guidelines

### Required Accessibility Features

1. **Keyboard Navigation**
   - All interactive elements are keyboard accessible
   - Proper tab order for medical workflows
   - Escape key handling for modals and dropdowns

2. **Screen Reader Support**
   - Proper ARIA labels for medical context
   - Role attributes for medical data regions
   - Live regions for dynamic medical updates

3. **Color and Contrast**
   - WCAG 2.1 AA compliance (4.5:1 for normal text)
   - Color is never the only indicator for medical status
   - High contrast mode support

4. **Touch Targets**
   - Minimum 44px × 44px for all interactive elements
   - Adequate spacing between touch targets
   - Enhanced targets for mobile medical applications

### Medical Context Accessibility

```tsx
// Example of accessible medical status indicator
export function MedicalStatus({ status, label, description }: MedicalStatusProps) {
  const statusConfig = {
    normal: { color: 'text-medical-success', icon: '✓', ariaLabel: 'Normal' },
    warning: { color: 'text-medical-warning', icon: '⚠', ariaLabel: 'Warning' },
    critical: { color: 'text-text-critical', icon: '⚠', ariaLabel: 'Critical' }
  };

  const config = statusConfig[status];

  return (
    <div className="flex items-center gap-2" role="status" aria-label={`${label}: ${config.ariaLabel}`}>
      <span className={clsx('text-lg', config.color)} aria-hidden="true">
        {config.icon}
      </span>
      <span className="text-medical-body font-sf-pro-text text-ink-medical">
        {label}
      </span>
      {description && (
        <span className="text-medical-caption text-medical-muted">
          {description}
        </span>
      )}
    </div>
  );
}
```

## Component Quality Standards

### Required for Every Component

1. **Props are typed and exported** for composition
2. **forwardRef** for interactive elements
3. **Apple healthcare design compliance** using design system tokens
4. **Accessibility features** appropriate for medical context
5. **No business logic** - components are presentation only
6. **Error boundaries** for critical medical components
7. **Loading states** for async medical data
8. **Professional medical aesthetic** that builds trust

### File Organization

```
src/components/atoms/Button/
├── Button.tsx              ← Main component
├── Button.test.tsx         ← Test file
├── Button.stories.tsx      ← Storybook stories (optional)
└── index.ts                ← Re-export
```

### Testing Requirements

```tsx
// Example test for medical component
import { render, screen } from '@testing-library/react';
import { Button } from './Button';

describe('Button', () => {
  it('meets accessibility requirements', () => {
    render(<Button>Schedule Appointment</Button>);
    const button = screen.getByRole('button', { name: 'Schedule Appointment' });
    
    expect(button).toBeInTheDocument();
    expect(button).toHaveClass('min-h-[44px]'); // Touch target requirement
  });

  it('applies medical error styling correctly', () => {
    render(<Button variant="critical">Emergency Contact</Button>);
    const button = screen.getByRole('button');
    
    expect(button).toHaveClass('bg-medical-error');
  });

  it('supports keyboard navigation', () => {
    render(<Button>Test</Button>);
    const button = screen.getByRole('button');
    
    button.focus();
    expect(button).toHaveFocus();
    expect(button).toHaveClass('focus-visible:ring-2');
  });
});
```

## Integration with Other Skills

This skill works with:
- **apple-healthcare-design**: Provides design tokens and patterns
- **web-artifacts-builder**: General React patterns and scaffolding
- **vitest-component-test**: Testing patterns for components

## Best Practices

1. **Always use design system tokens** from `apple-healthcare-design` — never invent a color or spacing value inline
2. **Prioritize accessibility** in medical applications — WCAG 2.1 AA is a hard requirement, not a stretch goal
3. **Test with real medical workflows** to ensure usability — `getByRole` first in `vitest-component-test`
4. **Maintain professional aesthetic** appropriate for healthcare — trust is the design goal
5. **Document medical-specific features** for compliance — note the prop's clinical purpose
6. **Use semantic HTML** for better accessibility — `<button>`, not `<div role="button">`
7. **Implement proper error states** for medical data — never silent fail in a clinical context
8. **Follow Apple's interaction patterns** — `scale-95` on active, `focus-visible:ring-2` rings, minimal elevation
9. **Respect the dependency direction** — if you're tempted to import "up the tier", you've found a design bug
10. **Strip business knowledge from primitives** — `Button` knows nothing about appointments

---

*This skill ensures React components maintain Apple's design excellence while meeting the specific needs of healthcare applications, including accessibility, trust-building, and medical workflow optimization.*