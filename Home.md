# Welcome to the Scripts Loader Wiki

## Overview

The Scripts Loader Wiki serves as your comprehensive guide to efficiently manage and dynamically load JavaScript files within your web applications. Crafted with adaptability in mind, this lightweight library simplifies script management, adeptly handles dependencies, and seamlessly integrates external scripts. Its flexible loading strategies promise a reliable solution to manage script loading complexities, empowering developers in their web application development process.

> [!NOTE]
> While the library supports TypeScript during development, the released version includes only JavaScript files and a map file. This deliberate choice ensures ease of use without additional dependencies or frameworks.

## Purpose

Have you ever encountered the frustration of repeatedly pressing <kbd>Ctrl</kbd> + <kbd>F5</kbd> on a website, only to witness certain JavaScript files obstinately refuse to load? The Scripts Loader stands as a steadfast solution to this common issue faced during script loading via HTML. The challenge often emerges from the varied nature of JavaScript files—while some stand independently, others rely on additional files for proper execution. This divergence in dependencies leads to unpredictable behavior, causing script failures that disrupt entire web applications. Our library confronts these challenges head-on, ensuring seamless and dependable script loading without the hassle of missing dependencies.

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

For developers operating within Integrated Development Environments (IDEs), these schemas offer structured formats to enhance the editing experience:

1. [JSON Schema](https://cdn.jsdelivr.net/gh/Mubarrat/scripts-loader@1.x/schema.json)
   - JSON format schema for validation and code hinting in compatible IDEs.

2. [XSD Schema](https://cdn.jsdelivr.net/gh/Mubarrat/scripts-loader@1.x/schema.xsd)
   - XSD format schema aiding XML-based editing environments, facilitating validation and autocomplete functionalities.

These schemas prove invaluable, ensuring script compatibility, validating configurations, and enhancing the overall development process within supported IDEs.

## Rendering Mode

The Scripts Loader provides two distinct rendering modes, each with its own approach and considerations regarding script loading and execution:

### 1. **Document Injection**

Document injection relies on adding script tags directly to the DOM, enabling precise control over script loading and execution:

- **Controlled Execution:** Utilizes `document.head` and `onload/onerror` events to manage the loading sequence and error handling.
- **Sequential Loading:** Ensures scripts load and execute synchronously, preserving the defined order and managing dependencies effectively.
- **Security Emphasis:** Minimizes XSS risks by specifying script sources within the code and avoiding dynamic loading from external sources.

### 2. **AJAX Loading**

AJAX loading involves fetching scripts from remote sources via asynchronous requests:

- **Execution Mechanism:** Uses methods like `new Function()` or `eval()` to execute fetched scripts, potentially posing security risks if not appropriately validated.
- **Asynchronous Loading:** Allows parallel loading of scripts, potentially enhancing performance but may lead to dependency-related issues if not handled meticulously.
- **Browser Compatibility Considerations:** Might face constraints due to Cross-Origin Resource Sharing (CORS) policies, impacting its compatibility across different browsers.

Each rendering mode has distinct advantages and considerations, and the choice between them depends on factors such as security requirements, script complexity, and dependency management within your application.

## Why Document Injection Over AJAX Loading?

**1. Execution Control with Document Rendering:**

- **Document.head and onload/onerror Events:** Document injection leverages these browser features to control script execution. It ensures scripts load and execute within the defined order, allowing better control over dependencies and handling errors through the `onerror` event.

- **Sequential Loading:** Document injection adds scripts synchronously, ensuring they are executed in the specified order, crucial for managing dependencies without encountering issues related to asynchronous loading or race conditions.

**2. Security Considerations:**

- **Mitigating XSS Risks:** Document injection minimizes the risk of Cross-Site Scripting (XSS) attacks. By directly specifying script sources within the code and avoiding dynamic loading from remote sources, it reduces the potential attack surface for XSS vulnerabilities compared to AJAX loading.

**3. Browser Compatibility and Ease of Implementation:**

- **Cross-Browser Compatibility:** Document injection typically exhibits better compatibility across various browsers compared to AJAX loading. AJAX loading might face constraints due to Cross-Origin Resource Sharing (CORS) policies, whereas document injection operates within the scope of the webpage's origin.

- **Simplified Code Structure:** Document injection involves simpler code implementation, aiding readability and maintenance, particularly in scenarios with complex dependencies. It streamlines the process by automatically managing script dependencies based on the provided order.

**4. Rendering Mechanisms:**

- **Document Rendering Mode:** Utilizes the document object and its methods like `document.head` for appending scripts. It also employs the `onload` and `onerror` events for handling successful script loads or errors.

- **AJAX Rendering Mode:** Involves methods like `new Function()` or `eval()` to execute scripts fetched via AJAX, which might pose higher security risks if not appropriately validated.

By prioritizing document injection over AJAX loading, your Scripts Loader library adopts a security-conscious and reliable approach, ensuring better script control, minimized security risks, and enhanced cross-browser compatibility within web applications.

Let's see at the side-by-side comparison:

| Criteria                   | Document Injection                | AJAX Loading                         |
|----------------------------|-----------------------------------|--------------------------------------|
| **Execution Control**      | Utilizes `document.head` and `onload/onerror` events for controlled execution and error handling. | Uses methods like `new Function()` or `eval()` for script execution.       |
| **Loading Mechanism**      | Sequential loading ensures scripts execute in defined order, managing dependencies effectively. | Asynchronous loading allows parallel loading but might lead to dependency issues. |
| **Security Consideration** | Mitigates XSS risks by specifying script sources within code, reducing XSS attack surface. | Might pose higher security risks if script validation is not stringent.       |
| **Browser Compatibility**  | Typically exhibits better compatibility across browsers, operating within the webpage's origin. | Might face constraints due to Cross-Origin Resource Sharing (CORS) policies.  |
| **Code Complexity**        | Simpler code structure aids readability and maintenance, particularly with complex dependencies. | Might involve more intricate code for handling asynchronous loading scenarios. |
