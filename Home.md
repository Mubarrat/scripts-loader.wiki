# Welcome to the Scripts Loader Wiki

## Overview

The Scripts Loader Wiki acts as your comprehensive guide to efficiently managing and dynamically loading JavaScript files within web applications. This lightweight library simplifies script management, adeptly handles dependencies, and seamlessly integrates external scripts. Its flexible loading strategies promise a reliable solution to manage script loading complexities, empowering developers in their web application development process.

> [!NOTE]
> While the library supports TypeScript during development, the released version includes only JavaScript files and a map file. This deliberate choice ensures ease of use without additional dependencies or frameworks.

## Purpose

Ever experienced the frustration of repeatedly pressing <kbd>Ctrl</kbd> + <kbd>F5</kbd> on a website, only to witness certain JavaScript files obstinately refuse to load? The Scripts Loader stands as a steadfast solution to this common issue faced during script loading via HTML. The challenge often emerges from the varied nature of JavaScript files—while some stand independently, others rely on additional files for proper execution. This divergence in dependencies leads to unpredictable behavior, causing script failures that disrupt entire web applications. Our library confronts these challenges head-on, ensuring seamless and dependable script loading without the hassle of missing dependencies.

With innate support for both JSON and XML syntaxes, integrating and utilizing this library becomes effortlessly intuitive. Its user-friendly design empowers developers to effortlessly manage and load scripts, simplifying even the most complex dependencies. Bid farewell to wrestling with intricate script loading processes—the Scripts Loader streamlines integration, offering a dependable and streamlined solution.

### Why No CSS Support?

Curious why CSS support isn't part of this library? Unlike JavaScript files that demand precise dependency handling, CSS files, dynamically loaded, tend to be more self-contained. Typically, CSS files don't heavily rely on external dependencies for their functionality; they can often resolve themselves even if additional dependencies aren't explicitly specified.

By focusing specifically on JavaScript loading and dependency management, our library addresses the critical challenges associated with script loading, maintaining simplicity, and effectiveness in handling intricate JavaScript dependencies.

## Installation
### Download
Access our latest [release files](https://github.com/Mubarrat/scripts-loader/releases) directly from this GitHub repository.

#### Contents
Upon download and extraction, you'll find a structure resembling this:
```
scripts-loader
├── scripts-loader.js
├── scripts-loader.js.map
└── scripts-loader.min.js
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

1. [JSON Schema](https://cdn.jsdelivr.net/gh/Mubarrat/scripts-loader@1.x/schema.json)
   - JSON format schema for validation and code hinting in compatible IDEs.

2. [XSD Schema](https://cdn.jsdelivr.net/gh/Mubarrat/scripts-loader@1.x/schema.xsd)
   - XSD format schema aiding XML-based editing environments, facilitating validation and autocomplete functionalities.

These schemas prove invaluable, ensuring script compatibility, validating configurations, and enhancing the overall development process within supported IDEs.

## Rendering Mode

The Scripts Loader offers two distinct rendering modes, each with its approach and considerations regarding script loading and execution:

### 1. **Document Injection**

Document injection involves adding script tags directly to the DOM, enabling precise control over script loading and execution:

- **Controlled Execution:** Utilizes `document.head` and `onload/onerror` events for loading sequence control and error handling.
- **Sequential Loading:** Ensures scripts load synchronously, preserving the defined order and managing dependencies effectively.
- **Security Emphasis:** Minimizes XSS risks by specifying script sources within the code and avoiding dynamic loading from external sources.

### 2. **AJAX Loading**

AJAX loading entails fetching scripts from remote sources through asynchronous requests:

- **Execution Mechanism:** Employs methods like `new Function()` or `eval()` for executing fetched scripts, potentially posing security risks without proper validation.
- **Asynchronous Loading:** Allows parallel loading of scripts, enhancing performance, but might lead to dependency-related issues if not handled meticulously.
- **Browser Compatibility:** Might face constraints due to Cross-Origin Resource Sharing (CORS) policies, impacting compatibility across different browsers.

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

---

And here is the table comparing Document Injection and AJAX Loading:

---

|Criteria|Document Injection|AJAX Loading|
|--|--|--|
|**Execution Control**|Utilizes `document.head` and `onload/onerror` events for controlled execution and error handling.|Uses methods like `new Function()` or `eval()` for script execution.|
|**Loading Mechanism**|Sequential loading ensures scripts execute in defined order, managing dependencies effectively.|Asynchronous loading allows parallel loading but might lead to dependency issues.|
|**Security Consideration**|Mitigates XSS risks by specifying script sources within code, reducing XSS attack surface.|Might pose higher security risks if script validation is not stringent.|
|**Browser Compatibility**|Typically exhibits better compatibility across browsers, operating within the webpage's origin.|Might face constraints due to Cross-Origin Resource Sharing (CORS) policies.|
|**Code Complexity**|Simpler code structure aids readability and maintenance, particularly with complex dependencies.|Might involve more intricate code for handling asynchronous loading scenarios.|