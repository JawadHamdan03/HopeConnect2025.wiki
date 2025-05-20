All API routes are prefixed with /api/

Role-based access middleware is applied on sensitive endpoints

Key URI patterns:

POST /api/auth/login

GET /api/orphans (admin only)

POST /api/sponsorship (sponsor role)

GET /api/volunteer/tasks (volunteer role)

POST /api/revenue/revenue (admin)

GET /api/trust/reviews/:orphanageId (public)