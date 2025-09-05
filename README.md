# HelloDrewform

## Overview
HelloDrewform is a modern web application built for real estate professionals to onboard and integrate with the HelloDrew AI assistant platform. The application provides a seamless multi-step form experience that collects information about agents' tools, preferences, and requirements to deliver a personalized AI solution.

## Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org/) with App Router
- **UI Library**: React 19
- **Styling**: 
  - Tailwind CSS for utility-first styling
  - CSS Modules for component-specific styling
- **Form Handling**: 
  - React Hook Form for validation and state management
  - React Phone Number Input for international phone formatting
- **UI Components**: Ant Design (antd) for pre-built components
- **Email Integration**: Mailgun.js for automated email notifications
- **Performance Optimization**: TurboPack for faster development builds

## Features

- **Multi-step Form Flow**: Guided user journey through several specialized pages
- **Tool Integration Selection**: Interface for selecting CRM, calendar, and transaction management tools
- **Feature Selection**: Customizable AI feature selection based on user needs
- **Mobile Responsive Design**: Fully responsive layout that works on all device sizes
- **Form Validation**: Client-side validation for all user inputs
- **Session Storage**: Preserves form data between steps using browser session storage
- **Automated Email Notifications**: Sends confirmation emails to users and notifications to the team

## Project Structure

- `/src/app`: Main application code using Next.js App Router
  - `/api`: API routes for email handling
  - `/landingpage`: Initial landing page and form
  - `/secretpage`, `/getyoupage`, `/newsecretpage`, `/talkpage`: Multi-step form pages
  - `/finalpage`: Confirmation page after form submission
- `/public`: Static assets including images and fonts
  - `/fonts`: Custom Harmonia Sans font family
  - `/images`: UI images and integration logos

## Getting Started

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up environment variables:
   ```
   MAILGUN_API_KEY=your_mailgun_api_key
   MAILGUN_DOMAIN=your_mailgun_domain
   ```
4. Run the development server:
   ```bash
   npm run dev
   ```
5. Open [http://localhost:3000](http://localhost:3000) to view the application

## Build and Deployment

Build the application for production:
```bash
npm run build
```

Start the production server:
```bash
npm start
```

## Optimization

This project utilizes:
- Custom font optimization
- Image optimization with Next.js Image component
- TurboPack for faster development builds
