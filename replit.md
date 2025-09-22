# KMRL IDMS - Intelligent Document Management System

## Overview

KMRL IDMS is an enterprise document management system designed for Kochi Metro Rail Limited (KMRL). The system processes PDF documents through OCR (Optical Character Recognition) and uses AI-powered classification to categorize content by department. It features a modern React frontend with a FastAPI backend, supporting both English and Malayalam text processing.

The application handles document upload, processing, OCR text extraction, and department-based content classification using DistilBERT models. It's built as a full-stack TypeScript application with a focus on enterprise document workflows and multilingual support.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite for fast development and optimized builds
- **UI Library**: Shadcn/ui components with Radix UI primitives
- **Styling**: Tailwind CSS with custom design system
- **State Management**: React Query (@tanstack/react-query) for server state
- **Component Structure**: Modular components with clear separation of concerns

The frontend follows a component-based architecture with reusable UI components, custom hooks, and a centralized API layer. The design system implements KMRL's corporate identity with Material Design principles adapted for enterprise use.

### Backend Architecture
- **Primary Backend**: FastAPI (Python) for document processing and AI operations
- **Frontend Server**: Express.js (Node.js) serving as a proxy to FastAPI
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **File Processing**: OCR with Tesseract, PDF processing with PyMuPDF
- **AI/ML**: DistilBERT for department classification, custom preprocessing for multilingual text

The Express server acts as a development proxy, routing `/api/v1` requests to the FastAPI backend while serving the React frontend. This architecture separates document processing concerns from frontend serving.

### Data Storage
- **Primary Database**: PostgreSQL with async support
- **ORM**: Drizzle ORM with TypeScript schema definitions
- **File Storage**: Local filesystem for uploaded documents and processed outputs
- **Session Management**: Connect-pg-simple for PostgreSQL-backed sessions

Database schema includes tables for documents, extracted text (OCR results), and department content classifications with proper foreign key relationships and UUID primary keys.

### Authentication and Authorization
- **Session Management**: Express sessions with PostgreSQL store
- **User Schema**: Basic user model with username/password authentication
- **Security**: CORS configuration, input validation, and secure session handling

Currently implements a foundation user system that can be extended with role-based access control for different organizational departments.

## External Dependencies

### Core Infrastructure
- **Neon Database**: Serverless PostgreSQL hosting (`@neondatabase/serverless`)
- **Replit Platform**: Development environment with custom Vite plugins
- **Google Fonts**: Inter for English text, Noto Sans Malayalam for Malayalam support

### AI and Document Processing
- **Tesseract OCR**: Text extraction from PDF documents
- **DistilBERT**: Transformer model for department classification
- **PyMuPDF (fitz)**: PDF document parsing and image extraction
- **OpenCV**: Image preprocessing for improved OCR accuracy

### UI and Styling
- **Radix UI**: Accessible component primitives for complex UI elements
- **Tailwind CSS**: Utility-first CSS framework with custom design tokens
- **Lucide React**: Consistent icon library for the interface
- **React Hook Form**: Form state management with validation

### Development Tools
- **TypeScript**: Type safety across the entire application stack
- **ESBuild**: Fast bundling for production builds
- **PostCSS**: CSS processing with Tailwind CSS integration
- **React Query**: Server state management and caching