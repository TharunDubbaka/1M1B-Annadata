# 1M1B-Annadata
Annadata AI is a Retrieval-Augmented Generation (RAG) based crop advisory assistant that provides farmers with reliable and source-grounded agricultural guidance through a conversational interface.
# Annadata AI - Crop Advisory RAG Assistant

## Overview

Annadata AI is a Retrieval-Augmented Generation (RAG) based crop advisory assistant designed to provide trustworthy, source-grounded agricultural guidance to farmers. The system helps users make informed decisions related to irrigation scheduling, pest management, sowing windows, soil health, fertilizer application, and climate-related farming practices.

Unlike generic AI chatbots that may generate inaccurate agricultural advice, Annadata AI retrieves information from verified agricultural documents and generates responses only from those sources. Every answer is accompanied by supporting references, improving transparency, reliability, and user trust.

---

## Problem Statement

Smallholder and marginal farmers often rely on informal advice, personal experience, or delayed access to agricultural experts when making important farming decisions. Incorrect decisions regarding irrigation, fertilizers, or pest management can lead to reduced crop yields, wasted resources, and environmental damage.

Traditional AI chatbots may hallucinate information, making them unsuitable for high-stakes agricultural recommendations. Farmers need a system that provides accurate, explainable, and source-backed advice.

---

## Solution

Annadata AI combines information retrieval with generative AI to deliver reliable crop advisory support.

When a farmer submits a question, the system searches a curated agricultural knowledge base containing verified documents such as irrigation guides, pest management handbooks, soil health bulletins, sowing calendars, fertilizer advisories, and climate-risk reports. Relevant content is retrieved and passed to a language model, which generates an answer grounded entirely in the retrieved information.

The system also displays the source documents used and refuses to provide recommendations when no relevant information is available.

---

## Key Features

* Conversational crop advisory chatbot
* Retrieval-Augmented Generation (RAG) architecture
* Source-grounded answers with citations
* Knowledge base visibility for transparency
* Retrieval log showing matched documents and scores
* Safe response generation with reduced hallucinations
* Graceful refusal when relevant information is unavailable

---

## AI Technologies Used

* Retrieval-Augmented Generation (RAG)
* Natural Language Processing (NLP)
* Large Language Models (LLMs)
* Keyword/Semantic Information Retrieval
* Explainable AI through source citation and retrieval logs

---

## System Architecture

Farmer Question

↓

Query Processing

↓

Knowledge Base Retrieval

↓

Relevant Document Chunks

↓

LLM-Based Answer Generation

↓

Answer + Source Citations

---

## Knowledge Base

The prototype uses a curated agricultural knowledge base consisting of:

* Irrigation Scheduling Guide
* Pest and Disease Handbook
* Soil Health Bulletin
* Sowing Calendar
* Fertilizer Advisory Notes
* Climate Risk Bulletin

---

## Sustainable Development Goals (SDGs)

### Primary SDG

**SDG 2 – Zero Hunger**

Improve agricultural productivity and decision-making for smallholder farmers.

### Secondary SDG

**SDG 15 – Life on Land**

Promote sustainable use of fertilizers, pesticides, and natural resources.

---

## Expected Impact

Annadata AI aims to provide farmers with quick access to reliable agricultural information whenever they need it. By enabling better decisions on irrigation, pest management, and fertilizer application, the system can help reduce crop losses, improve resource efficiency, and encourage sustainable farming practices.

The solution has the potential to support agricultural extension workers, agronomy students, and rural communities by making trusted agricultural knowledge more accessible.

---

## Responsible AI Considerations

### Transparency

Every answer includes supporting source references so users can verify the information.

### Safety

The system refuses to answer when relevant source material is unavailable instead of generating potentially harmful recommendations.

### Fairness

The knowledge base is designed around general agronomic principles rather than specific commercial interests.

### Privacy

The prototype does not collect or store personal user information, farm data, or location data.

---

## Current Limitations

* Uses a small static knowledge base
* Limited retrieval capabilities compared to production-scale systems
* No real-time weather integration
* No IoT sensor integration
* English-only interface

---

## Future Enhancements

* Vector database and embedding-based retrieval
* Integration with ICAR and government agricultural publications
* Real-time weather and climate data integration
* Soil sensor and IoT support
* Multilingual support for regional languages
* WhatsApp and SMS-based deployment
* Mobile application development

---

## Conclusion

Annadata AI demonstrates how Retrieval-Augmented Generation can be applied to agriculture to deliver trustworthy, explainable, and sustainable crop advisory support. By grounding AI responses in verified agricultural knowledge, the system helps farmers make better decisions while reducing the risks associated with AI hallucinations.

---

### Developed for

**1M1B × IBM SkillsBuild AI for Sustainability Virtual Internship**

### Project Title

**Annadata AI - Crop Advisory RAG Assistant**
