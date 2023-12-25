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