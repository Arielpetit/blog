---
title: "Clean Architecture in Modern Web Apps"
excerpt: "Principles for building scalable and maintainable frontend applications."
categories:
  - tech
  - architecture
tags:
  - design-patterns
  - javascript
header:
  teaser: /assets/images/post-2-teaser.jpg
---

Building a web application is easy. Building one that remains maintainable after two years of rapid development is hard. This is where Clean Architecture comes in.

## Separation of Concerns

The core principle of Clean Architecture is the separation of concerns. Your business logic should not depend on your UI framework, and your UI should not be tightly coupled to your API client.

### Layers of Clean Architecture
1. **Entities**: Business objects.
2. **Use Cases**: Application-specific business rules.
3. **Interface Adapters**: Controllers, Gateways, Presenters.
4. **Frameworks & Drivers**: The Web, Databases, UI.

By following these layers, you can ensure that your application is testable, independent of the UI, and independent of external agencies.
