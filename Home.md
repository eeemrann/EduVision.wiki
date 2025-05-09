# 📘 EduVision - Software Requirements Specification

> *AI-powered web-based application for transforming academic materials into structured study aids*

***


**Version:** 1.0

**Prepared By:** 

*  Anas Wasik - 2252421010 
*  Faiza Tashmeah - 2252421042
*  Md. Rajaya Rabby Ador - 2252421100
*  Mahdi Hasan Emran - 2252421112
*  Ariyana Rubaiya Chowdhury - 2252421116

**Institution:** Bangladesh University of Professionals

**Date:** May 7, 2025

## 📑 Table of Contents

- [Revision History](#revision-history)
- [1. Introduction](#1-introduction)
  - [1.1 Purpose](https://github.com/eeemrann/EduVision/wiki/1.-Introduction#11-purpose)
  - [1.2 Document Conventions](https://github.com/eeemrann/EduVision/wiki/1.-Introduction#12-document-conventions)
  - [1.3 Intended Audience and Reading Suggestions](https://github.com/eeemrann/EduVision/wiki/1.-Introduction#13-intended-audience-and-reading-suggestions)
  - [1.4 Product Scope](https://github.com/eeemrann/EduVision/wiki/1.-Introduction#14-product-scope)
  - [1.5 References](https://github.com/eeemrann/EduVision/wiki/1.-Introduction#15-references)
- [2. Overall Description](#2-overall-description)
  - [2.1 Product Perspective](#21-product-perspective)
  - [2.2 Product Functions](https://github.com/eeemrann/EduVision/wiki/2.-Overall-Description#22-product-functions)
  - [2.3 User Classes and Characteristics](https://github.com/eeemrann/EduVision/wiki/2.-Overall-Description#23-user-classes-and-characteristics)
  - [2.4 Operating Environment](https://github.com/eeemrann/EduVision/wiki/2.-Overall-Description#24-operating-environment)
  - [2.5 Design and Implementation Constraints](https://github.com/eeemrann/EduVision/wiki/2.-Overall-Description#25-design-and-implementation-constraints)
  - [2.6 User Documentation](https://github.com/eeemrann/EduVision/wiki/2.-Overall-Description#26-user-documentation)
  - [2.7 Assumptions and Dependencies](https://github.com/eeemrann/EduVision/wiki/2.-Overall-Description#27-assumptions-and-dependencies)
- [3. External Interface Requirements](https://github.com/eeemrann/EduVision/wiki/3.-External-Interface-Requirements)
  - [3.1 User Interfaces](https://github.com/eeemrann/EduVision/wiki/3.-External-Interface-Requirements#31-user-interfaces)
  - [3.2 Hardware Interfaces](https://github.com/eeemrann/EduVision/wiki/3.-External-Interface-Requirements#32-hardware-interfaces)
  - [3.3 Software Interfaces](https://github.com/eeemrann/EduVision/wiki/3.-External-Interface-Requirements#33-software-interfaces)
  - [3.4 Communications Interfaces](https://github.com/eeemrann/EduVision/wiki/3.-External-Interface-Requirements#34-communications-interfaces)
- [4. System Features](https://github.com/eeemrann/EduVision/wiki/4.-Features#44-document-summarization)
  - [4.1 User Registration and Authentication](https://github.com/eeemrann/EduVision/wiki/4.-Features#41-user-registration-and-authentication)
  - [4.2 Document Uploading System](https://github.com/eeemrann/EduVision/wiki/4.-Features#42-document-uploading-system)
  - [4.3 Note and Documentation Storing](https://github.com/eeemrann/EduVision/wiki/4.-Features#43-note-and-documentation-storing)
  - [4.4 Document Summarization](#44-ai-powered-note-generation)
  - [4.5 AI-powered Note Generation](https://github.com/eeemrann/EduVision/wiki/4.-Features#45-ai-powered-note-generation)
  - [4.6 Flash Card Generation](#46-quiz-generation)
  - [4.7 Quiz Generation](https://github.com/eeemrann/EduVision/wiki/4.-Features#441-description-and-priority)
  - [4.8 Search and Retrieval System](https://github.com/eeemrann/EduVision/wiki/4.-Features)
  - [4.9 ChatBot Assistance](https://github.com/eeemrann/EduVision/wiki/4.-Features#49-chatbot-assistance)
  - [4.10 Collaboration Mode](https://github.com/eeemrann/EduVision/wiki/4.-Features#411-collaboration-mode)
- [5. Other Nonfunctional Requirements](https://github.com/eeemrann/EduVision/wiki/5.-Other-Nonfunctional-Requirements)
  - [5.1 Performance Requirements](https://github.com/eeemrann/EduVision/wiki/5.-Other-Nonfunctional-Requirements#51-performance-requirements)
  - [5.2 Safety Requirements](https://github.com/eeemrann/EduVision/wiki/5.-Other-Nonfunctional-Requirements#52-safety-requirements)
  - [5.3 Security Requirements](https://github.com/eeemrann/EduVision/wiki/5.-Other-Nonfunctional-Requirements#53-security-requirements)
  - [5.4 Software Quality Attributes](https://github.com/eeemrann/EduVision/wiki/5.-Other-Nonfunctional-Requirements#54-software-quality-attributes)
  - [5.5 Business Rules](https://github.com/eeemrann/EduVision/wiki/5.-Other-Nonfunctional-Requirements#55-business-rules)
- [6. Other Requirements](https://github.com/eeemrann/EduVision/wiki/6.-Other-Requirements)
  - [6.1 Data Privacy](https://github.com/eeemrann/EduVision/wiki/6.-Other-Requirements#61-data-privacy-and-security)
  - [6.2 Personalization and Adaptive Learning](https://github.com/eeemrann/EduVision/wiki/6.-Other-Requirements#62-personalization-and-adaptive-learning)
  - [6.3 Analytics and Reporting](https://github.com/eeemrann/EduVision/wiki/6.-Other-Requirements#64-content-management)
  - [6.4 Content Management](https://github.com/eeemrann/EduVision.wiki.git#64-content-management)
  - [6.5 Internationalization (i18n) and Accessibility](https://github.com/eeemrann/EduVision/wiki/6.-Other-Requirements#65-internationalization-i18n-and-accessibility)
  - [6.6 Disaster Recovery](https://github.com/eeemrann/EduVision/wiki/6.-Other-Requirements#66-disaster-recovery)
    - [Appendix A: Glossary](https://github.com/eeemrann/EduVision/wiki/6.-Other-Requirements#appendix-a-glossary)
    - [Appendix B: Analysis Models](https://github.com/eeemrann/EduVision/wiki/6.-Other-Requirements#appendix-b-analysis-models)
    - [Appendix C: To Be Determined List](https://github.com/eeemrann/EduVision/wiki/6.-Other-Requirements#appendix-b-analysis-models)

## 📑 Revision History

| Name | Date | Reason For Changes | Version |
|------|------|-------------------|---------|
|      |      |                   |         |
|      |      |                   |         |
|      |      |                   |         |

