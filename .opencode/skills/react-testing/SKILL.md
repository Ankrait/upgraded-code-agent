Here is a comprehensive skill file for AI agents testing React applications:

```markdown
---
name: react-testing
description: Comprehensive React testing expert covering React Testing Library, hooks, components, and E2E. Use for unit tests, integration tests, and end-to-end testing of React applications with TypeScript.
version: 1.0.0
---

# React Testing Skill

Complete testing strategy for React applications: component unit tests, hook tests, integration tests, and E2E user journeys. Prioritizes accessibility-first queries and user-centric testing patterns.

## Quick Decision Guide

| Test Type | Tool | When to Use |
|-----------|------|-------------|
| **Component Unit** | React Testing Library | Single component logic, props, state |
| **Hook Unit** | renderHook + @testing-library/react | Custom hooks isolation |
| **Integration** | React Testing Library + MSW | Component + API interaction |
| **E2E Critical Paths** | Playwright | User flows across pages |

---

## 1. React Testing Library (RTL) - Primary Tool

### Philosophy
**Test behavior, not implementation.** If you refactor from Redux to Context or change component structure, tests should still pass.

### Query Priority (Strict Order)

Always try queries in this order [react.dev](https://react.dev):

1. **`getByRole`** - Accessibility-first (buttons, headings, textboxes)
2. **`getByLabelText`** - Form inputs with labels
3. **`getByPlaceholderText`** - Last resort for inputs
4. **`getByText`** - Non-interactive content
5. **`getByTestId`** - Only when semantic queries fail (e.g., dynamic content)

```typescript
// ✅ GOOD: Accessible queries
const submitButton = screen.getByRole('button', { name: /submit/i });
const emailInput = screen.getByLabelText(/email address/i);
const heading = screen.getByRole('heading', { name: /welcome/i });

// ❌ BAD: Implementation details
const button = screen.getByTestId('submit-btn'); // Avoid if possible
const input = document.querySelector('.input-field'); // Never use
```

### User Interactions with userEvent

**Always use `userEvent` over `fireEvent`** for realistic simulations [lobehub.com](https://lobehub.com/bg/skills/agents-inc-skills-web-testing-react-testing-library):

```typescript
import userEvent from '@testing-library/user-event';

test('form submission flow', async () => {
  const user = userEvent.setup(); // Setup per test
  const handleSubmit = jest.fn();
  
  render(<LoginForm onSubmit={handleSubmit} />);
  
  const emailInput = screen.getByLabelText(/email/i);
  const passwordInput = screen.getByLabelText(/password/i);
  const submitBtn = screen.getByRole('button', { name: /sign in/i });
  
  // Type like a real user (includes focus, keydown, input, keyup)
  await user.type(emailInput, 'test@example.com');
  await user.type(passwordInput, 'secret123');
  
  // Click triggers hover, mousedown, focus, mouseup, click
  await user.click(submitBtn);
  
  expect(handleSubmit).toHaveBeenCalledWith({
    email: 'test@example.com',
    password: 'secret123'
  });
});
```

### Async Patterns

```typescript
// Waiting for element to appear (mutation observed)
await screen.findByText('Success message'); // auto-waits, auto-retry

// Waiting for condition
await waitFor(() => {
  expect(screen.getByRole('alert')).toHaveTextContent('Loaded');
});

// Waiting for removal
await waitForElementToBeRemoved(() => screen.queryByText('Loading...'));

// ⚠️ NEVER use arbitrary timeouts
await new Promise(r => setTimeout(r, 1000)); // FLAKY!
```

### Custom Render with Providers

Create a test utility to wrap components with context providers [skillmd.ai](http://skillmd.ai/how-to-build/programming-in-react/):

```typescript
// test-utils.tsx
import { render as rtlRender } from '@testing-library/react';
import { BrowserRouter } from 'react-router-dom';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ThemeProvider } from './ThemeContext';

const createTestQueryClient = () => new QueryClient({
  defaultOptions: { queries: { retry: false } }
});

export function render(ui: React.ReactElement, options = {}) {
  const queryClient = createTestQueryClient();
  
  const Wrapper = ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>
        <ThemeProvider>
          {children}
        </ThemeProvider>
      </BrowserRouter>
    </QueryClientProvider>
  );
  
  return rtlRender(ui, { wrapper: Wrapper, ...options });
}

// Re-export everything
export * from '@testing-library/react';
export { userEvent } from '@testing-library/user-event';
```

---

## 2. Testing Hooks

Use `renderHook` for isolated hook testing:

```typescript
import { renderHook, waitFor, act } from '@testing-library/react';
import { useApi } from './useApi';

test('useApi fetches data', async () => {
  const { result } = renderHook(() => useApi('/users'));
  
  // Initial state
  expect(result.current.isLoading).toBe(true);
  expect(result.current.data).toBeNull();
  
  // Wait for async operation
  await waitFor(() => {
    expect(result.current.isLoading).toBe(false);
  });
  
  expect(result.current.data).toEqual([{ id: 1, name: 'John' }]);
});

test('useCounter increments', () => {
  const { result } = renderHook(() => useCounter());
  
  act(() => {
    result.current.increment();
  });
  
  expect(result.current.count).toBe(1);
});
```

---

## 3. Component Testing Patterns

### Form Testing

```typescript
test('validates required fields', async () => {
  const user = userEvent.setup();
  render(<ContactForm />);
  
  const submitBtn = screen.getByRole('button', { name: /send/i });
  await user.click(submitBtn);
  
  // Check for validation messages
  expect(await screen.findByText(/name is required/i)).toBeInTheDocument();
  expect(screen.getByText(/email is required/i)).toBeInTheDocument();
});

test('submits with valid data', async () => {
  const user = userEvent.setup();
  const onSubmit = jest.fn();
  
  render(<ContactForm onSubmit={onSubmit} />);
  
  // Fill form using accessible labels
  await user.type(screen.getByLabelText(/full name/i), 'Jane Doe');
  await user.type(screen.getByLabelText(/email/i), 'jane@example.com');
  await user.type(screen.getByLabelText(/message/i), 'Hello world');
  
  // Select from dropdown
  await user.selectOptions(
    screen.getByLabelText(/priority/i), 
    'high'
  );
  
  // Check checkbox
  await user.click(screen.getByLabelText(/agree to terms/i));
  
  await user.click(screen.getByRole('button', { name: /send/i }));
  
  expect(onSubmit).toHaveBeenCalledWith({
    name: 'Jane Doe',
    email: 'jane@example.com',
    message: 'Hello world',
    priority: 'high',
    termsAccepted: true
  });
});
```

### Testing Loading/Error States

```typescript
test('handles loading and error states', async () => {
  server.use(
    rest.get('/api/user', (req, res, ctx) => {
      return res(ctx.status(500), ctx.json({ error: 'Server down' }));
    })
  );
  
  render(<UserProfile userId="123" />);
  
  // Loading state
  expect(screen.getByText(/loading/i)).toBeInTheDocument();
  
  // Error state
  await waitFor(() => {
    expect(screen.getByRole('alert')).toHaveTextContent(/server down/i);
  });
  
  // Retry functionality
  const retryBtn = screen.getByRole('button', { name: /retry/i });
  await userEvent.click(retryBtn);
});
```

### Testing Modals/Portals

```typescript
test('modal opens and closes', async () => {
  const user = userEvent.setup();
  render(<ModalTrigger />);
  
  // Open modal
  await user.click(screen.getByRole('button', { name: /open modal/i }));
  
  // Modal content within portal
  const modal = await screen.findByRole('dialog');
  expect(within(modal).getByText(/confirm action/i)).toBeInTheDocument();
  
  // Close with ESC
  await user.keyboard('{Escape}');
  await waitForElementToBeRemoved(screen.queryByRole('dialog'));
});
```

---

## 4. E2E Testing with Playwright

For critical user journeys in React apps [skillmd.ai](http://skillmd.ai/how-to-build/e2e-testing-18/):

```typescript
// e2e/login.spec.ts
import { test, expect } from '@playwright/test';

// Page Object Model for maintainability
class LoginPage {
  constructor(private page) {}
  
  readonly emailInput = this.page.getByLabel('Email');
  readonly passwordInput = this.page.getByLabel('Password');
  readonly submitBtn = this.page.getByRole('button', { name: 'Sign In' });
  readonly errorAlert = this.page.getByRole('alert');
  
  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitBtn.click();
  }
  
  async goto() {
    await this.page.goto('/login');
  }
}

test('user can login and access dashboard', async ({ page }) => {
  const loginPage = new LoginPage(page);
  
  await loginPage.goto();
  await loginPage.login('user@example.com', 'password123');
  
  // Verify navigation
  await expect(page).toHaveURL('/dashboard');
  await expect(page.getByRole('heading', { name: /dashboard/i })).toBeVisible();
  
  // Verify localStorage/session updates
  const token = await page.evaluate(() => localStorage.getItem('token'));
  expect(token).toBeTruthy();
});

test('shows error for invalid credentials', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login('wrong@example.com', 'wrongpass');
  
  await expect(loginPage.errorAlert).toContainText('Invalid credentials');
  await expect(page).toHaveURL('/login'); // Stays on login page
});
```

---

## 5. Common Anti-Patterns to AVOID

```typescript
// ❌ Testing implementation details
test('internal state updates', () => {
  const { container } = render(<Counter />);
  // Never query DOM nodes directly
  const button = container.querySelector('.btn-primary');
  // Never check internal state
  expect(component.instance().state.count).toBe(0);
});

// ❌ Testing what user cannot see
test('checks hidden props', () => {
  render(<Component data-testid="comp" internalProp={123} />);
  expect(screen.getByTestId('comp')).toHaveAttribute('data-internal');
});

// ❌ Not awaiting async operations
test('flaky async test', () => {
  render(<AsyncComponent />);
  // Missing await!
  screen.getByText('Loaded content'); // May fail intermittently
});

// ❌ Testing multiple concerns
test('monolithic test', () => {
  // Tests login, navigation, settings update, logout all at once
  // Hard to debug when fails
});
```

---

## 6. File Organization

```
src/
  components/
    Button/
      Button.tsx
      Button.test.tsx          # Co-located unit test
      Button.stories.tsx       # Storybook (if used)
  hooks/
    useAuth.ts
    useAuth.test.ts          # Hook tests
  test/
    setup.ts                 # Jest/Vitest setup
    server.ts                # MSW server setup
    utils.tsx                # Custom render, helpers
e2e/
  login.spec.ts              # Playwright E2E
  checkout.spec.ts
```

---

## 7. Debugging Flaky Tests

When tests fail intermittently:

1. **Add waitFor for async operations** - Don't assume sync timing
2. **Use findBy queries** - They wait for elements to appear
3. **Check for animation delays** - Use `skipAnimations` in testing config
4. **Isolate tests** - Ensure proper cleanup between tests (`cleanup()` or `resetMocks()`)
5. **Use real timers** for intervals: `jest.useRealTimers()` or `vi.useRealTimers()`

```typescript
// Debug helper
const debugTest = async () => {
  screen.debug(); // Prints DOM to console
  screen.debug(screen.getByRole('form')); // Print specific subtree
  console.log(prettyDOM(container)); // Formatted DOM
};
```

---

## 8. Commands Reference

```bash
# Run specific test file
npm test -- Button.test.tsx

# Run in watch mode
npm test -- --watch

# Debug mode
npm test -- --debug

# Coverage
npm test -- --coverage --watchAll=false

# E2E
npx playwright test --headed
npx playwright test --ui        # Interactive UI mode
```

---

## AI Agent Instructions

When generating tests:

1. **Check existing patterns** first - Look for existing `*.test.tsx` files to match style
2. **Prioritize accessibility** - Use `getByRole` before `getByTestId`
3. **Use userEvent** - Never use `fireEvent` for new tests
4. **Wrap in providers** - Import custom `render` from test-utils, don't use raw RTL render
5. **Test user outcomes** - Assert what user sees (text, buttons, alerts), not internal state
6. **Handle loading states** - Always wait for async operations with `findBy` or `waitFor`
7. **Mock external APIs** - Use MSW for integration tests, not real network calls
8. **Generate E2E** - For critical paths (login, payment, signup) generate Playwright tests too
```