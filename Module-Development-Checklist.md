## Planning
1. PRD
-- Define value prop and behaviour of the module
-- Identify building blocks / widgets that need to be exposed by this module (eg: an attendance widget that will be used on the home page)
-- Identify which are the other modules necessary for this module to work (eg: attendance will need school, students and classes)
-- Identify which are the configuration options that the module will use (eg: in case of attendance, config for attendance days of week, config for semester start date)
2. Schema Definition (if not defined by NDEAR)

## Backend
1. Create DTOs to define your schemas
2. Create controller with all the planned API endpoints 
3. Document the methods needed to be implemented in adapters (need to automate this)
4. Implement a reference adapter

## Admin UI
1. Define the config schema for the configuration options needed by the module
2. Add the config schema to the backend repo metadata folder
3. Ingest default config values into the /config endpoint

## Frontend
1. Define the pages/views for the module
2. Plan and implement the simple and composite components, and any other reusable components
3. Create and document the embeddable components that can be embedded into other pages (eg: an attendance widget)
4. Implement the frontend

## Others
1. Submit PR for module
2. Test the module 
-- Get the module added to sandbox
-- Test module as a standalone webpage
-- PWA mode
-- Test module by embedding into a mobile app via webview
3. Performance benchmarking
4. Create / Update wiki pages for module (feature description, key design principles)


TODO : Boilerplate code and template for writing and testing a module