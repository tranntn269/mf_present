# 💥 Micro-Frontend and Chaos

> _Presented by Nguyen Thi Ngoc Tran — July 17, 2025_  
> Frontend Developer @ Booking1A (Team 3)

---

## 🧭 Agenda

- Architecture Overview  
- Why do we need Micro-Frontend?  
- Communication between MFs  
- Will MF really solve our problems?  
- Demo  

---

## 🏗 Architecture Overview

### What is Micro-Frontend?

Micro-Frontend (MF) is an architectural style where **a single frontend application is composed of multiple smaller, independent apps**, each built and deployed separately.  
It applies microservice principles to the frontend, improving scalability and autonomy.

---

## ❓ Why Micro-Frontend?

- Large, monolithic frontends are **hard to maintain and scale**.  
- Multiple teams working on the same app leads to **merge conflicts and dependency chaos**.  
- MF allows teams to **work independently**, choose their **own frameworks**, and **deploy separately**.  
- Perfect for **B2B/B2C platforms** that serve multiple brands or markets.

---

## 🕐 When should we consider Micro-Frontend?

✅ When the application is large and built by multiple teams.  
✅ When each module can evolve independently.  
✅ When you need separate deployments per domain or feature.  
🚫 Avoid MF for small, single-team projects — it adds unnecessary complexity.

---

## ⚙️ How to implement Micro-Frontend

- **Module Federation** (Webpack 5)  
- **Web Components**  
- **iFrames** (legacy, isolated)  
- **Shared Libraries**

Each approach has trade-offs in terms of **isolation**, **dependency management**, and **communication**.

---

## 🧩 Other Techniques

| Technique | Pros | Cons |
|------------|------|------|
| **iFrame** | Easy isolation | Poor integration, heavy |
| **Shared Libraries** | Reusable, consistent design | Versioning conflicts |
| **Web Components** | Framework-agnostic | Requires polyfills, styling limits |

---

## 🧠 Multi-framework / Multi-version Support

> Can Micro-Frontend work across multiple frameworks and versions?

✅ **Yes**, if communication is well defined and dependencies are isolated.

Examples:  
- Angular 14 ↔️ Angular 19  
- React ↔️ Angular  

---

## 🧱 Monorepo vs Polyrepo

| Structure | Description | Use Case |
|------------|--------------|----------|
| **Monorepo** | All MFs in a single repo | Easy integration, shared tooling |
| **Polyrepo** | Each MF in its own repo | Independent lifecycle and CI/CD |

Both can work — **depends on your organization’s release strategy**.

---

## 🔗 Communication Between Micro-Frontends

**Key Question:**  
> Should we really share data between MFs?  

The most common example is the **currently logged-in user**.

### 💬 Communication Techniques

- API  
- Query Params  
- Custom Events  
- Shared State Services  
- Redux or NgRx  
- Local Storage  

👉 Choose based on your **architecture**, **framework**, and **security constraints**.

---

## ⚡ Dev Example: Shared State Service

> “Hey bro, what should I do to create an instance for you?”

🤣 A reminder that shared state in MFs must be managed carefully — avoid unexpected coupling between apps.

---

## 🤝 DevOps Collaboration

> “Don’t make me hot 😤🔥”

- DevOps plays a key role in orchestrating builds and deployments.  
- Define **consistent URLs, namespaces, and routing rules** across MFs.  
- Clear documentation prevents deployment chaos.

---

## 🎥 Demo

Demonstrated how different Micro-Frontend modules communicate and share state while maintaining isolation and deployment independence.

---

## 💡 Key Takeaways

- Micro-Frontend brings **flexibility and autonomy** but also **complexity**.  
- Choose your **communication strategy** and **repo structure** wisely.  
- Collaboration between **Dev**, **QA**, and **DevOps** is critical to success.

---

## 🧠 Presenter Note

> I shared lessons learned from real projects at LEAP (Booking1A) —  
> focusing on communication, compatibility, and problem-solving in multi-version Angular Microfrontends.

---
Link PP: https://docs.google.com/presentation/d/1v91uwcfGBuEKDBSflGWLBuxbqVnGaPVmk1f8_aqa07I/edit?slide=id.p1#slide=id.p1
