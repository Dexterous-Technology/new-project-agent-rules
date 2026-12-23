# MERN standards

**How to use.** This is a menu for writing a repo's "Project rules", and a yardstick for audits.

- **Existing repo:** the pattern its code already follows wins. Write that pattern down. Do not copy in a rule the code does not follow, unless the user wants it for new code; then say "new code only".
- **New repo:** use these as defaults and confirm them with the user.
- Copy only the rules that apply, with this repo's real paths. Skip the rest.

## Structure

- Group code by feature, not only by technical type, once there is more than a handful of features.
- Backend: routes handle HTTP and validation. Each business action lives in its own file, for example `modules/<feature>/actions/<verbNoun>.action.ts`, and reads top to bottom as the workflow.
- Frontend: pages compose, components display, and data fetching lives in one API layer or in query hooks.
- Helpers are plain functions or a plain object of functions. Plain imports.
- No dependency injection framework, event bus, or workflow engine driven by JSON config.
- Split a file when it does more than one job; about 250 lines is a good moment to look.

## API

- Validate all outside input at the edge: request body, params, query, webhooks. Use the library the repo has; for a new TypeScript repo, zod.
- Use one error shape and one error handler.
- With separate frontend and backend, define each request and response once. In a monorepo use a shared package. In split repos one repo owns a `contract/` folder and the other keeps an exact copy; change the owner's copy first.
- Changing a route, payload field or error code that is in use needs the user's approval.

## MongoDB

- Every query that serves a user is limited to what that user, or their organisation, may see.
- In multi-tenant projects every tenant collection carries the tenant key, and its indexes start with it.
- Add an index for each new frequent query. Mention new indexes when reporting; building one can load a live database.
- Page or limit any list that can grow. Avoid one query per item in a loop.
- Soft delete (`deletedAt`) if the project does so already, or as the default in a new one.
- Agents write migrations; the user runs them.

## React

- Server data lives in the query library if there is one, not copied into global state.
- Handle loading, empty and error states.
- Use effects for syncing with something outside React, not for values that can be computed while rendering.
- Reuse the existing UI components and design tokens before adding new ones.
- Hiding a button is not access control; the backend checks too.

## TypeScript and JavaScript

- TypeScript: strict in new repos. Avoid `any` and casts that hide a real mismatch.
- JavaScript: stay in JavaScript. Moving to TypeScript is its own project, and the user's decision.

## Security and logging

- Secrets come from the environment. Never commit or log them. Encrypt third-party credentials stored in the database.
- Never build queries by passing raw request objects to MongoDB.
- Log enough to trace a request: what ran, for whom, and the result. No tokens or personal content.

## Tests

- Test business rules, access rules and bugs that were fixed. Skip tests that only repeat the implementation.
- Use the existing test tool. Tests never use live services or the real `.env`.
