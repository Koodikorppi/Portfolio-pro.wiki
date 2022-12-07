## General information

Portfolio Pro online website builder tool for professionals to showcase their work such as images, videos, and engineering projects.  Main target groups are engineering and media students and young professionals.

Non-coding persons need visual WYSIWYG editors and enough personalization options to express their professional personality and tone of voice.

In the market there is already a lot of free but still highly customizable site builders with fabulous themes. Analysing competitors and finding the core functions could be difficult without large scale user interviews and surveys.

## Technical requirements
- React v18.2.0
- Node.js v16.13.2
- AWS:
  - Amplify
  - Lamda
  - PostgreSQL
  - S3
## Functional requirements
- *As a graphic designer, I want to showcase my designs, so that I can demonstrate my skills to employers.*  
  - Feature: Resizable box component to add small or large images to showcase graphic design  
  - Feature: Editable text component to tell additional story behind the design
- *As a freelancer photographer, I want online image gallery to showcase my best shots to potential customers.*  
  - Feature: Large background images and resizable smaller images  
- *As an engineer, I want platform to demonstrate project phases so that employers can view my thought process.*  
  - Feature: Horizontally scrolling component to showcase project phases  
## Non-functional requirements
GDPR may have affect on emails stored during the login and new user verification process
## Interfaces 
User with any browser is viewing the React (AWS Amplify) frontend which is connected to (AWS API Gateway) backend which uses (AWS RDS PostgreSQL) database by using AWS Lambdas.