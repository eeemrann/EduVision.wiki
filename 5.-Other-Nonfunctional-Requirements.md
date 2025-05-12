# 5. Other Nonfunctional Requirements

## 5.1 Performance Requirements

**Response Time**  
- AI-generated responses are expected within 3–5 seconds under average load.
- Page load times for authenticated users will not exceed 4 seconds under normal operations.

**Scalability**  
- System must handle at least 1000 concurrent users without performance degradation.
- Backend will auto-scale via cloud hosting to manage traffic spikes.

**Availability**  
- Platform will maintain 99.5% uptime (excluding scheduled maintenance).
- A fallback mechanism will provide cached AI responses or static content if the OpenAI API is unavailable.

**Throughput**  
- System supports approx. 50 quiz/flashcard submissions per second during peak.
- Admin queries and analytics return results within 2–3 seconds.

**Tools and Infrastructure Used**  
- Asynchronous request handling via Django  
- Load balancing and auto-scaling through cloud infrastructure  
- Caching using Redis (or Memcached)  
- API rate-limiting and database indexing

---

## 5.2 Safety Requirements

- **Manual Review:** Admins can manually verify AI-generated responses flagged by users.
- **Admin Tools:** Admins can access and manage flagged content.
- **User Feedback:** In-app system for reporting AI errors or unsafe outputs.

**Tools & APIs Used**  
- Custom Admin Panel (likely built with Django)  
- Integrated frontend/backend flagging and feedback mechanisms

---

## 5.3 Security Requirements

- **JWT-Based Authentication:** Secure login and session handling using JSON Web Tokens.
- **Role-Based Access Control:** Admin modules are restricted by permissions.
- **Secure API Communication:** Protected with middleware, HTTPS, and strict auth policies.

**Tools & APIs Used**  
- JWT (JSON Web Token)  
- Django’s built-in authentication  
- HTTPS & secure API middleware

---

## 5.4 Software Quality Attributes

- **AI Output Validation:** Admins regularly review outputs for accuracy.
- **Continuous Feedback:** AI improves using feedback without altering the core model.
- **Crash Resistance:** Handles malformed inputs and overloads safely.

**Tools & APIs Used**  
- OpenAI API  
- Google Cloud Translation API  
- Custom validation & exception handling logic

---

## 5.5 Business Rules

- **Admin Dashboard:** Stakeholders monitor usage and performance.
- **Engagement Tracking:** Monitors user interaction and informs strategy.
- **User Reporting:** Auto-generated reports help assess educational outcomes.

**Tools & APIs Used**  
- Custom Admin Interface (Django or similar)  
- Aggregated database queries  
- Flashcard/quiz performance logging
