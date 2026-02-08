# Phase II: Full-Stack Web Application - Constitution

**Project**: Hackathon Evolution - Task Management System
**Version**: 1.0.0
**Ratified**: 2026-02-01
**Last Amended**: 2026-02-01

## Core Principles

### I. Technology Stack (NON-NEGOTIABLE)

**Frontend Stack:**
- **Framework**: Next.js 15+ (App Router architecture)
- **Styling**: Tailwind CSS (utility-first approach)
- **Animation**: Framer Motion (for interactive, professional UI)
- **Icons**: Lucide React (consistent, modern iconography)
- **TypeScript**: Strict mode enabled for type safety

**Backend Stack:**
- **Framework**: FastAPI (Python 3.13+)
- **ORM**: SQLModel (type-safe database operations)
- **Database**: Neon Serverless Postgres
- **Authentication**: Better Auth with JWT tokens
- **API Standards**: RESTful (GET, POST, PUT, DELETE, PATCH)

**Rationale**: This stack provides modern, type-safe development with excellent performance, developer experience, and scalability for a production-grade task management system.

### II. User Isolation & Security (NON-NEGOTIABLE)

**User Isolation Rule:**
- ALL database queries MUST filter by `user_id` extracted from Better Auth JWT tokens
- NO data can be accessed across user boundaries
- JWT validation MUST occur on every authenticated endpoint
- User context MUST be established at the middleware/dependency injection level

**Security Requirements:**
- JWT tokens validated on every request
- Passwords hashed with bcrypt (minimum 12 rounds)
- HTTPS enforced in production
- CORS properly configured
- SQL injection prevention via SQLModel parameterized queries
- XSS prevention via proper output encoding
- CSRF protection for state-changing operations

**Rationale**: Multi-tenant data isolation is critical for user privacy and regulatory compliance. Security must be built-in from day one, not retrofitted.

### III. UI/UX Excellence (NON-NEGOTIABLE)

**Professional & Eye-Catching Design:**
- Modern, clean interface with attention to visual hierarchy
- Smooth animations and transitions using Framer Motion
- Consistent spacing, typography, and color palette
- Interactive feedback for all user actions
- Loading states, error states, and empty states properly designed

**Mobile Responsiveness:**
- Mobile-first design approach
- Breakpoints: mobile (< 640px), tablet (640-1024px), desktop (> 1024px)
- Touch-friendly targets (minimum 44x44px)
- Responsive navigation patterns

**Key Features:**
- Professional search functionality with debouncing
- Advanced filtering (status, priority, date ranges)
- Priority tagging with visual indicators
- Drag-and-drop task reordering
- Real-time updates and optimistic UI

**Rationale**: The UI must stand out in a competitive landscape. Professional design and smooth interactions create user delight and drive adoption.

### IV. RESTful API Standards (NON-NEGOTIABLE)

**HTTP Methods:**
- `GET`: Retrieve resources (idempotent, cacheable)
- `POST`: Create new resources
- `PUT`: Full resource replacement
- `PATCH`: Partial resource updates
- `DELETE`: Remove resources

**Response Standards:**
- Status codes: 200 (OK), 201 (Created), 204 (No Content), 400 (Bad Request), 401 (Unauthorized), 403 (Forbidden), 404 (Not Found), 422 (Validation Error), 500 (Server Error)
- Consistent JSON response format:
  ```json
  {
    "success": true,
    "data": {...},
    "message": "Optional message",
    "errors": []
  }
  ```
- Pagination for list endpoints (limit, offset, total)
- Filtering, sorting, and search via query parameters

**Rationale**: RESTful standards ensure API predictability, ease of integration, and alignment with industry best practices.

### V. Test-First Development (NON-NEGOTIABLE)

**Testing Strategy:**
- **Frontend**: Jest + React Testing Library for components
- **Backend**: pytest for API endpoints and business logic
- **E2E**: Playwright for critical user flows
- **Coverage**: Minimum 80% code coverage for business logic

**TDD Workflow:**
1. Write test cases (Red)
2. Get user approval on test scenarios
3. Implement feature to pass tests (Green)
4. Refactor for quality (Refactor)

**Rationale**: Test-first development catches bugs early, documents expected behavior, and enables confident refactoring.

### VI. Monorepo Structure

**Directory Organization:**
```
/frontend          # Next.js application
/backend           # FastAPI application
/specs             # All specifications
  /features        # Feature specifications
  /api             # API contract specifications
  /database        # Database schema specifications
  /ui              # UI/UX specifications
/history           # Historical records
  /prompts         # Prompt History Records
  /adr             # Architecture Decision Records
/.spec-kit         # Configuration and tooling
/.specify          # SDD templates and scripts
```

**Rationale**: Clear separation of concerns with centralized specification management enables parallel development and clear ownership.

### VII. Development Workflow

**Spec-Driven Development (SDD) Process:**
1. **Specify** (`/sp.specify`): Define feature requirements in spec.md
2. **Plan** (`/sp.plan`): Create architectural plan in plan.md
3. **Tasks** (`/sp.tasks`): Break down into testable tasks in tasks.md
4. **Implement** (`/sp.implement`): Execute tasks following TDD
5. **Review**: Code review, testing, and approval
6. **Deploy**: Automated deployment pipeline

**Branching Strategy:**
- `main`: Production-ready code
- `develop`: Integration branch
- `feature/*`: Feature branches
- `fix/*`: Bug fix branches

**Rationale**: SDD ensures requirements are clear before implementation, reducing rework and improving quality.

## Quality Standards

### Code Quality
- TypeScript strict mode (frontend)
- Type hints and Pydantic models (backend)
- ESLint + Prettier (frontend)
- Black + isort + mypy (backend)
- No `any` types without justification
- Meaningful variable and function names

### Performance
- Frontend: First Contentful Paint < 1.5s
- API: p95 latency < 200ms for CRUD operations
- Database: Proper indexing on user_id and frequently queried fields
- Pagination for all list endpoints

### Accessibility
- WCAG 2.1 AA compliance
- Semantic HTML
- Keyboard navigation support
- Screen reader compatibility
- Proper ARIA labels

## Governance

**Constitution Authority:**
- This constitution supersedes all other development practices
- All code reviews must verify compliance with these principles
- Amendments require documented rationale and team approval

**Non-Negotiables:**
- User isolation rule cannot be bypassed
- Security requirements are mandatory
- UI/UX standards must be met
- RESTful API standards must be followed
- Test coverage minimums must be maintained

**Enforcement:**
- Pre-commit hooks for linting and formatting
- CI/CD pipeline blocks on test failures
- Code review checklist includes constitution compliance

---

**This constitution establishes the foundation for Phase II development. All specifications, plans, and implementations must align with these principles.**
