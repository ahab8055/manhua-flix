---
type: decision
area: backend+admin
status: accepted
created: 2026-12-13
updated: 2026-12-13
tags: [adr, auth, roles]
related: ["[[Backend-Auth]]", "[[Admin-Auth]]", "[[Admin-MOC]]"]
---
# ADR-009 Remove the `uploader` role

## Context
- The `uploader` role allowed a user to manage manhuas for channels they own, plus read-only channel access and upload jobs.
- No API granted it; it was set by hand in the DB. It carried gotchas such as nav/middleware mismatch ([[Admin-Gotchas]] #1).
- The user asked to remove it entirely (2026-12-13).

## Decision
- Only the role is removed. Roles are now `user` and `admin`.
- Backend:
  - `@Roles(...)` drops `uploader` in manhuas, channels (`GET /:id/owners`), colab-jobs and cloudinary.
  - The manhua ownership check is deleted, along with `ManhuasService`'s `requester` params and its `ChannelsService` dependency.
  - `ChannelsService.isUserChannelOwner` and `assertCanManageChannel` are deleted.
  - `GET /users/admin/list?role=` no longer accepts `uploader`.
- Admin:
  - Login allows only `admin`.
  - Middleware no longer routes by role, and the nav no longer filters by role.
  - The Users filter loses "Uploader". Channel UI says "owner".
- **Channel ownership is kept**: the `channels.uploader_user_id` column (name unchanged), the `channel_owners` table, owner assignment, and the subscriber/new-chapter notifications to owners.
- **No migration** (user choice). Any `role='uploader'` rows stay. They can't log into the admin and fail every role guard (not even `user` endpoints).

## Consequences
- An owner's account role is independent of ownership; owners are normally `user`.
- Leftover uploader accounts must be fixed by hand in the DB if they should use the app (`UPDATE users SET role='user' WHERE role='uploader'`).
- Don't reintroduce partial-admin roles without a fresh decision.

## Alternatives rejected
- Also dropping channel ownership: it would lose owner notifications and data.
- Migrating rows to `user`/`admin`: the user chose to leave them as they are.
