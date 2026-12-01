# Auth-as-a-service
Auth0 simplificado

Plataforma de Autenticação e Identidade (Auth-as-a-Service)
Objetivo: construir seu próprio "Auth0 simplificado".
Stack: Node.js/TypeScript (ou Go) no back, PostgreSQL, Redis, React no front de admin.
O que fazer:

Cadastro/login, senha com Argon2id, 2FA (TOTP), OAuth2 (Google/GitHub).

JWT + refresh tokens rotativos, revogação, sessions.

RBAC e multi-tenant básico.

Rate limiting, proteção contra brute force, logs de auditoria.
Segurança: CSRF, XSS, timing attacks, headers de segurança, criptografia de segredos.
Claude: use para gerar testes de segurança, revisar fluxos de auth e sugerir vetores de ataque.
Entrega: API documentada (OpenAPI) + dashboard admin + suíte de testes de integração.
