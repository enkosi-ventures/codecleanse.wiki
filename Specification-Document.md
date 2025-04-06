## 1. Overview

- **Objective:**  
  Build a browser-based, front-end–only tool that cleans code repositories for LLM submission. It will remove unwanted files (using both user-supplied and standard gitignore rules), filter out binaries, caches, and media files, and obfuscate sensitive data. The tool outputs either a cleaned zip archive or a concatenated document with annotated file paths.
  
- **Scope:**  
  Implemented as a static site (e.g., via GitHub Pages) using React. All processing is performed client-side to maximize privacy and performance.

---

## 2. Functional Requirements

### A. Core Features (MVP)

- **File Filtering & Manual Override:**
  - **Automatic Flagging:**  
    The system will initially flag files/folders for removal based on gitignore rules, binary/media detection, and sensitive data scanning.
  - **Manual File Override:**  
    Introduce functionality allowing users to manually de-select or re-select files and folders regardless of automatic flagging.  
    - **UI Review Panel:** Provide a file tree or list view where users can see all files flagged for removal along with those that are retained.
    - **Checkboxes or Toggle Controls:** Let users deselect flagged files (thus keeping them) or vice versa.
    - **Persisted Selection:** The manual selections should update the final output, ensuring that user preferences override automatic decisions.

- **Basic Sensitive Information Protection:**
  - **Standard Pattern Detection:**  
    - Use regex patterns to detect API keys, tokens, and credentials.
    - Replace sensitive data with configurable placeholder text.

- **Export Options:**
  - **Cleaned Zip Archive:**  
    - Package processed files into a zip archive while preserving directory structure.
  - **Concatenated Document:**  
    - Concatenate files into a single document with clear file path annotations.

- **Light Ad Integration:**
  - **Objective:**  
    - Integrate lightweight ad placements to serve either paid ad networks or internal promotions for your other paid tools.
  - **Implementation:**  
    - Embed ad placeholders (e.g., in the footer or sidebar) using static ad scripts.
    - Enable dynamic switching between external ads and internal banners through simple configuration.
    - Monitor ad performance using lightweight analytics without impacting the core processing.

### B. Future Enhancements (Post-MVP)

- **Enhanced Sensitive Data Handling:**  
  - Offer customizable detection patterns and context-aware masking.
- **Selective Retention:**  
  - Allow per-file override to retain specific files even if they match exclusion rules.
- **Advanced Export Options:**  
  - Provide LLM-specific formatting optimizations and token count estimations.
- **Integration Points:**  
  - Develop a minimal JavaScript API for IDE and CI/CD pipeline integration.

---

## 3. Technical Architecture

### A. Framework & Dependencies

- **Framework:**  
  - **React:** For a component-based, responsive UI.
- **Key Dependencies:**
  - **Material UI:** For pre-built UI components and styling.
  - **JSZip:** For generating zip archives.
  - **Micromatch:** For processing gitignore rules.
  - **Web Workers:** To offload intensive processing tasks.
  - **IndexedDB (Optional):** For temporary storage if needed.
  - **Ad Integration Scripts:** For serving and managing ad content (e.g., Google AdSense or custom scripts).

### B. Technical Architecture Diagram

```mermaid
flowchart LR
    A[React UI Components] --> B[File Upload & Analysis Module]
    B --> C[File Processing Engine]
    C --> D[Gitignore Filtering Module]
    C --> E[Sensitive Data Scanner]
    C --> F[Binary/Cache/Media Filter]
    D & E & F --> G[Export Engine]
    G --> H[Output: Cleaned Zip or Concatenated Document]
    A --> I[Ad Integration Module]
    I --> A
```

### C. Proposed Module / Directory Structure

```
/.github
  /workflows
    - ci.yml                // CI workflow steps for Github Actions
/src
  /components
    - FileUploader.tsx      // Handles file/directory uploads
    - AnalysisDashboard.tsx // Displays initial analysis (file count, sizes, gitignore detection)
    - ConfigurationPanel.tsx// Offers options for filtering and export settings
    - ProgressIndicator.tsx // Shows processing progress and status
    - ExportOptions.tsx     // Manages export as zip or concatenated document
    - AdBanner.tsx          // Renders ad placements in designated UI areas
  /hooks
    - useFileProcessing.ts  // Manages the overall state of a cleaning job
    - useWorkerManager.ts   // Encapsulates the logic for creating, communicating, and terminating the processing Web Worker
    - useConfiguration.ts   // Manages persistent or global user settings that aren't specific to a single processing job
  /modules
    - fileProcessing.ts     // Central orchestration for file processing tasks
    - gitignoreFilter.ts    // Applies user and standard gitignore rules
    - sensitiveScanner.ts   // Scans and obfuscates sensitive data
    - mediaBinaryFilter.ts  // Filters out binaries, caches, and media files
    - exportEngine.ts       // Generates output files (zip or concatenated document)
  /workers
    - processor.worker.ts   // Web Worker for offloading heavy processing tasks
  /utils
    - api.ts                // Utility functions for ad integration and API handling
    - storage.ts            // Helper functions for IndexedDB/local storage
  /styles
    - theme.ts              // Material UI theme specification
    - index.css             // For essential global definitions like fonts (all else handled by MUI styling)
  App.tsx                   // Main React component
  main.tsx                  // Application entry point
  vite-env.d.ts             // Vite TS type definitions
```

### D. Module Integration Checkpoints

- **Internal Module Integration:**  
  - Ensure file upload integrates seamlessly with the file processing engine.
  - Validate that outputs from gitignore filtering, sensitive scanning, and media filtering correctly feed into the export engine.
  - Confirm that the ad integration module displays correctly and does not interfere with core functionality.
- **Browser Compatibility:**  
  - Test across major browsers (Chrome, Firefox, Safari, Edge) to verify consistent behavior of File API, Web Workers, and streaming APIs.

---

## 4. Enhanced User Flow

1. **Upload & Initial Analysis:**
   - The user uploads a code directory via drag-and-drop or file picker.
   - The system performs an initial analysis: counting files, summarizing sizes and types, and detecting .gitignore files.

2. **Configuration:**
   - The UI presents recommended cleaning options based on the analysis.
   - Users can toggle the use of .gitignore rules, adjust sensitive data detection levels, and select the preferred export format.
   - Ad banners are displayed in designated, non-intrusive areas.

3. **Processing:**
   - File processing is executed in chunks via Web Workers to keep the UI responsive.
   - A progress indicator shows the current status and allows cancellation if necessary.

4. **Review & Export:**
   - A summary displays the actions taken (e.g., removed files, flagged sensitive content).
   - The user can then export the results as a cleaned zip archive or a concatenated document with annotated file paths.
   - Lightweight ad content is integrated into the UI throughout the process.

---

## 5. Implementation Phases

### Phase 1: MVP (2-3 months)
- Develop core file filtering (using both user and standard gitignore rules).
- Implement basic sensitive data scanning with a vetted set of regex patterns.
- Provide dual export options (zip and concatenated document).
- Build essential UI components for upload, configuration, processing, and export.
- Integrate light ad placeholders with static scripts.
- Set up initial Web Worker integration for offloading processing tasks.

### Phase 2: Enhancements (1-2 months)
- Improve memory management (e.g., via IndexedDB if needed) for large repositories.
- Enhance Web Worker utilization and implement cancelable, chunked processing.
- Add basic customization for sensitive data patterns.
- Refine ad integration based on user feedback and analytics.
- Implement additional UI enhancements such as more detailed progress reporting.

### Phase 3: Future Enhancements (Post-MVP)
- Advanced sensitive data customization and selective file retention mechanisms.
- LLM-specific export optimizations (e.g., token count estimations).
- API integration for external tools (IDE/CI/CD).
- Extended ad integration with dynamic ad serving capabilities.

---

## 6. Testing & Validation

### Testing Strategy
Test files (using `.test.tsx` or `.test.ts` suffix as appropriate) will be co-located with the source files (components, hooks, modules) they are testing within the `/src` directory.

- **Unit Testing:**  
  - Write tests for individual modules (e.g., gitignoreFilter.js, sensitiveScanner.js, exportEngine.js) using Vitest.
- **Integration Testing:**  
  - Validate interactions between file upload, processing engine, and export engine.
  - Ensure UI components correctly update based on processing state.
- **Performance Testing:**  
  - Benchmark processing times for various repository sizes.
  - Monitor browser memory usage and verify that Web Worker operations do not freeze the UI.
- **Cross-Browser Testing:**  
  - Confirm functionality across Chrome, Firefox, Safari, and Edge.

### Testing Workflow Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant UI as React UI
    participant WW as Web Worker (File Processor)
    participant FE as File Engine
    U->>UI: Upload Code Directory
    UI->>WW: Initiate Processing in Chunks
    WW->>FE: Apply Filtering (Gitignore, Sensitive Scan)
    FE->>WW: Return Processed Data
    WW->>UI: Update Processing Progress
    UI->>U: Display Processed Output & Export Options
```

---

## 7. Documentation & Deliverables

- **Internal Documentation:**  
  - Inline code comments for major modules.
  - Developer guides for module integration, state, and error handling.
- **External Developer Guides:**  
  - User documentation on tool usage.
  - Guides for ad integration and analytics configuration.
- **Changelog & Versioning:**  
  - Maintain detailed changelogs and version notes for each release.

---

## 8. Considerations & Risk Mitigation

- **Performance & Memory:**  
  - Monitor memory usage for large codebases.
  - Implement chunked processing and fallback mechanisms for unsupported browsers.
- **Security & Privacy:**  
  - Ensure no sensitive data is transmitted externally.
  - Ad integrations must comply with data protection and privacy regulations.
- **Browser Compatibility:**  
  - Continuously test File API, Web Workers, and streaming features across browsers.
- **User Experience:**  
  - Maintain a clear, non-intrusive UI that cleanly separates core functionality from ad content.
- **Continuous Integration (CI):**
  - A CI pipeline using GitHub Actions will be implemented to automatically run linters, tests, and production builds on pushes and pull requests, ensuring code quality and build integrity.
