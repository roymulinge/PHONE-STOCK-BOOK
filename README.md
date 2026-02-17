# Create a comprehensive README.md file for the Phone Stock Book project

import pypandoc

readme_content = """
# Phone Stock Book

Multi-tenant inventory management system for small shops.

---

## Product Vision

Phone Stock Book is a scalable SaaS platform designed to help small retail shops:

- Track inventory in real-time
- Manage multiple staff users
- Prevent stock confusion
- Maintain audit logs
- Access securely via mobile devices

Primary Objective:
Reduce friction in inventory tracking and eliminate manual stock errors.

---

## Core Principles

1. Strict shop-level data isolation
2. Reliability over trendiness
3. Simple mobile-first UI
4. Observability from day one
5. Designed for horizontal scalability

---

## System Architecture

### Backend
- Django
- Django REST Framework
- PostgreSQL (Production)
- SQLite (Development only)
- Redis (Caching + background jobs)
- Celery (Async tasks)

### Frontend
- React 
- TailwindCSS

### Infrastructure
- Docker
- Nginx
- GitHub Actions (CI/CD)
- Cloud hosting (AWS, Render, DigitalOcean)

---

## Database Design

### Shop
- id (UUID recommended)
- name
- owner_name
- email
- created_at
- updated_at

### User
- id
- username
- email
- password (hashed)
- shop (ForeignKey)
- role (admin / staff)
- is_active
- created_at

### Product
- id
- shop (ForeignKey, indexed)
- name
- description
- quantity
- price
- created_at
- updated_at
- is_deleted (soft delete)

### AuditLog
- id
- user (ForeignKey)
- product (ForeignKey)
- action (create/update/delete)
- old_data (JSON)
- new_data (JSON)
- timestamp

---

## API Design

Base URL: /api/

Authentication:
- POST /api/register/
- POST /api/login/
- POST /api/logout/

Products:
- GET /api/products/
- POST /api/products/
- GET /api/products/<id>/
- PUT /api/products/<id>/
- DELETE /api/products/<id>/

Users (Admin Only):
- GET /api/users/
- POST /api/users/

Audit Logs:
- GET /api/audit/

---

## Performance Strategy (20k–100k Users)

- Index shop_id in all relevant tables
- Pagination for all list endpoints
- Avoid N+1 queries
- Cache product lists per shop
- Use database transactions for stock updates
- Horizontal scaling with load balancer
- Redis caching layer
- Background workers for heavy tasks

---

## Security Design

- HTTPS only
- Strong password validation
- Rate limiting
- CSRF protection
- Strict shop-level query filtering
- Input validation
- Regular backups

---

## Deployment Plan

Environments:
- Local
- Staging
- Production

Docker Services:
- Backend
- PostgreSQL
- Redis
- Nginx

CI/CD:
1. Run tests
2. Build Docker image
3. Apply migrations
4. Deploy

---

## Observability

- Structured JSON logging
- Error tracking (Sentry)
- Performance monitoring (Prometheus/Grafana)
- Health check endpoint: /health/

---

## Local Setup Instructions

1. Clone repository
2. Create virtual environment
3. Install dependencies
4. Configure environment variables
5. Run migrations
6. Create superuser
7. Run server

---

## Long-Term Scalability Plan

Phase 1:
Single server deployment.

Phase 2 (10k+ users):
Add load balancer and caching.

Phase 3 (50k+ users):
Database read replicas, scaled workers, queue separation.

---

## Failure Planning

Prepare for:
- Database crash
- Cache failure
- Migration rollback
- High request spikes

Implement:
- Automated backups
- Rollback strategy
- Rate limiting
- Monitoring alerts

---

This project is designed to prioritize structural integrity, maintainability, and long-term scalability over short-term speed.
"""

file_path = "/mnt/data/Phone_Stock_Book_README.md"

pypandoc.convert_text(
    readme_content,
    'md',
    format='md',
    outputfile=file_path,
    extra_args=['--standalone']
)

file_path
