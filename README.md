# CivitOS
CivitOS “Every service has a seat at the table.”

# Project Mission Statement

A human-respecting operating system — **secure by design**, **private by default**, and **reliable without demanding expertise**.

This OS is built for real people who browse, communicate, and create. It is *not* designed for ad targeting, vendor lock-in, or telemetry harvesting. We borrow the best ideas from Windows, macOS, and Linux, while rejecting their worst habits.

---

## Core Architecture Principles

### 🧠 1. Tiny Core, Modular Everything
The kernel handles only scheduling, memory, and IPC.  
All drivers, services, and subsystems run in isolated user-space components.

### 🔐 2. Services Must “Log In”
Every service authenticates with a **capability request token**, declaring its identity and required privileges.  
Upgrading a service = **logout → replace → login**.

### 🔁 3. Hot-Swappable and Self-Healing
Most services are **stateless and restartable at runtime**.  
UX-critical services (graphics, input, networking) support **stateful or shadow upgrades** for seamless continuity.

### 👤 4. Security on Your Terms
Two trust modes:

| Mode | Behavior |
|------|----------|
| **High Security** | Every service upgrade requires user approval |
| **Trusted Mode** | User defines permissions during install — future upgrades auto-apply within those limits |

### 🛡️ 5. Privacy Is the Default State
- No silent telemetry  
- No ads  
- No hidden services  
- All permissions are visible, explainable, and reversible

### 🧷 6. Updates Without Fear
Every change is atomic and reversible.  
If something goes wrong, the system **rolls back automatically** — no user intervention required.

---

## Our Promise

This OS operates on a simple contract:

> **No surprises. No silent decisions. No irreversible actions.**

Only **clarity, control, and calm**.

---

