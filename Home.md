# Welcome to the Scripts Loader Wiki

## Overview

The Scripts Loader Wiki acts as your comprehensive guide to efficiently managing and dynamically loading JavaScript files within web applications. This lightweight library simplifies script management, adeptly handles dependencies, and seamlessly integrates external scripts. Its flexible loading strategies promise a reliable solution to manage script loading complexities, empowering developers in their web application development process.

> [!NOTE]
> While the library supports TypeScript during development, the released version includes only JavaScript files and a map file. This ensures ease of use without additional dependencies or frameworks.

## Purpose

Ever experienced the frustration of repeatedly pressing <kbd>Ctrl</kbd> + <kbd>F5</kbd> on a website, only for certain JavaScript files that refuse to load? The Scripts Loader is a reliable solution to this common issue faced during script loading via HTML. The challenge often arises from the JavaScript files—while some stand independently, others depend on additional files for proper execution. This variation in dependencies leads to inconsistent behavior, causing script failures that disrupt entire web applications. Our library encounters these challenges head-on, ensuring seamless and dependable script loading without the bother of missing dependencies.

With innate support for both JSON and XML syntaxes, integrating and utilizing this library becomes effortlessly intuitive. Its user-friendly design empowers developers to manage and load scripts effortlessly, simplifying even the most complex dependencies. Bid farewell to wrestle with intricate script loading processes—the Scripts Loader streamlines integration, offering a dependable and streamlined solution.

### Why No CSS Support?

Curious why CSS support isn't part of this library. Unlike JavaScript files that demand precise dependency handling, CSS files, dynamically loaded, tend to be more self-contained. Typically, CSS files don't heavily rely on external dependencies for their functionality; they can often resolve themselves even if additional dependencies aren't explicitly specified.

By focusing specifically on JavaScript loading and dependency management, our library addresses the critical challenges associated with script loading, maintaining simplicity, and effectiveness in handling intricate JavaScript dependencies.

## Installation
### Download
Access our latest [release files](https://github.com/Mubarrat/scripts-loader/releases) directly from this GitHub repository.

#### Contents
Download and extract it, you'll find a structure like this:
```
scripts-loader
├── scripts-loader.js
├── scripts-loader.js.map
├── scripts-loader.min.js
└── scripts-loader.min.js.map
```

### Link
For direct access:
```
https://cdn.jsdelivr.net/gh/Mubarrat/scripts-loader@1.x/dist/scripts-loader.js
```
For the minimized version:
```
https://cdn.jsdelivr.net/gh/Mubarrat/scripts-loader@1.x/dist/scripts-loader.min.js
```

### npm Installation
Visit our [package page](https://github.com/Mubarrat/scripts-loader/pkgs/npm/scripts-loader).

## Schemas for IDE Use

Developers working within Integrated Development Environments (IDEs) can benefit from structured formats enhancing the editing experience:

1. [JSON Schema](https://cdn.jsdelivr.net/gh/Mubarrat/scripts-loader@main/schema.json)
   - JSON format schema for validation and code hinting in compatible IDEs.

2. [XSD Schema](https://cdn.jsdelivr.net/gh/Mubarrat/scripts-loader@main/schema.xsd)
   - XSD format schema aiding XML-based editing environments, facilitating validation and autocomplete functionalities.

These schemas prove invaluable, ensuring script compatibility, validating configurations, and enhancing the overall development process within supported IDEs.

## Rendering Mode

The Scripts Loader offers three distinct rendering modes, each with its approach and considerations regarding script loading and execution:

### 1. **Document Injection**

Document injection involves adding script tags directly to the DOM, enabling precise control over script loading and execution:

- **Controlled Execution:** Utilizes `document.head` and `onload/onerror` events for loading sequence control and error handling.
- **Sequential Loading:** Ensures scripts load synchronously, preserving the defined order and managing dependencies effectively.
- **Security Emphasis:** Minimizes XSS risks by specifying script sources within the code and avoiding dynamic loading from external sources.

### 2. **AJAX Loading**

AJAX loading entails fetching scripts from remote sources through asynchronous requests:

- **Execution Mechanism:** Employs methods like `new Function()` or `eval()` for executing fetched scripts, potentially posing security risks without proper validation.
- **Asynchronous Loading:** Allows parallel loading of scripts, potentially improving performance but necessitates careful handling of dependencies.
- **Browser Compatibility:** Might face constraints due to Cross-Origin Resource Sharing (CORS) policies, impacting compatibility across different browsers.

### 3. **Fetching** `Added in version 1.1.0`

The "Fetching" mode combines the modern `fetch()` API with the potential use of the `new Function()` constructor for script execution:

- **Modern API Integration:** Leverages the `fetch()` API for making network requests, offering a cleaner promise-based syntax for handling requests and responses.
- **Potential Script Execution:** Might employ the `new Function()` constructor for executing fetched scripts, potentially posing security risks without proper validation.
- **Asynchronous Nature:** Operates asynchronously, allowing parallel loading of scripts and potentially enhancing performance.
- **CORS Handling:** Adheres to Cross-Origin Resource Sharing (CORS) policies, enabling secure data exchange between different origins.

Each rendering mode offers distinct advantages and considerations, with the choice between them depending on factors like security requirements, script complexity, and dependency management within your application.

## Why Document Injection Over AJAX Loading?

**1. Execution Control with Document Rendering:**

- **Document.head and onload/onerror Events:** Leverages these browser features for controlled script execution, ensuring defined order and handling errors through `onerror`.

- **Sequential Loading:** Adds scripts synchronously, crucial for managing dependencies without asynchronous loading issues.

**2. Security Considerations:**

- **Mitigating XSS Risks:** Reduces XSS attack surface by specifying script sources within the code, avoiding dynamic loading from remote sources.

**3. Browser Compatibility and Ease of Implementation:**

- **Cross-Browser Compatibility:** Exhibits better compatibility across various browsers, operating within the webpage's origin.

- **Simplified Code Structure:** Involves simpler code implementation, aiding readability, and maintenance, especially with complex dependencies.

**4. Rendering Mechanisms:**

- **Document Rendering Mode:** Utilizes `document.head` for appending scripts and employs `onload` and `onerror` events for handling successful loads or errors.

- **AJAX Rendering Mode:** Involves `new Function()` or `eval()` for executing scripts fetched via AJAX, potentially posing security risks without proper validation.

Prioritizing document injection over AJAX loading ensures better script control, minimized security risks, and enhanced cross-browser compatibility within web applications.

Side-By-Side Comparison:

|Criteria|Document Injection|AJAX Loading|Fetching Mode|
|---|---|---|---|
|**Execution Control**| Uses `document.head` and `onload/onerror` for controlled execution and error handling. | Utilizes methods like `new Function()` or `eval()` for script execution, potentially posing security risks. | Leverages the modern `fetch()` API for making network requests and handling responses and may use `new Function()`. |
|**Loading Mechanism**| Sequential loading ensures scripts execute in a defined order, managing dependencies effectively. | Asynchronous loading allows parallel loading but might lead to dependency issues. | Operates asynchronously, enabling parallel script loading and offers enhanced performance possibilities. |
|**Security Consideration**| Mitigates XSS risks by specifying script sources within code, reducing XSS attack surface. | May pose higher security risks if script validation is not stringent. | Adheres to CORS policies, ensuring secure data exchange between origins and may require validation for scripts. |
|**Browser Compatibility**| Typically exhibits better compatibility across browsers, operating within the webpage's origin. | Might face constraints due to Cross-Origin Resource Sharing (CORS) policies. | Offers modern support across various browsers and network environments. |
|**Code Complexity**| Simpler code structure aids readability and maintenance, particularly with complex dependencies. | Might involve more intricate code for handling asynchronous loading scenarios. | Provides a cleaner and more intuitive promise-based syntax for handling network requests and responses. |