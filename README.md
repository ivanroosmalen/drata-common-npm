# @drata/common

Common DTOs and interfaces shared across drata microservices.

## Installation

```bash
npm install @drata/common
```

Or for local development:

```bash
npm install file:../common-npm
```

## Usage

```typescript
import { PaginationQueryDto, PaginatedResponse } from '@drata/common';
```

## Exports

- `PaginationQueryDto` - DTO for pagination query parameters
- `PaginatedResponse<T>` - Interface for paginated API responses

## Building

```bash
npm run build
```

This will compile TypeScript to JavaScript in the `dist` directory.

