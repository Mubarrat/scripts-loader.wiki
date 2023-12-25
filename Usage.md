## Usage Examples

Explore various implementation scenarios to grasp the versatility of Scripts Loader:

### Scenario 1: Basic Script Loading

Learn how to load simple scripts using the Scripts Loader:

```javascript
const myScripts = [
  { name: "jquery", sources: ["https://code.jquery.com/jquery-3.6.0.min.js"] },
  { name: "my-custom-script", sources: ["/path/to/my-script.js"], dependencies: ["jquery"] }
];

$ls(myScripts); // Load using document injection.
// Or, $ls.document(myScripts);
```

### Scenario 2: Advanced Dependency Handling

Discover advanced techniques for managing script dependencies:

```javascript
const myScripts = [
  { name: "main-script", sources: ["https://example.com/main.js"] },
  { name: "dependency-1", sources: ["https://example.com/dependency-1.js"] },
  { name: "dependency-2", sources: ["https://example.com/dependency-2.js"], dependencies: ["dependency-1"] }
];

$ls.ajax(myScripts); // Load using AJAX fetching
```

### Scenario 3: Conditional Loading

Explore conditional loading based on certain criteria:

```javascript
const isMobile = /* your mobile detection logic */;
const scriptToLoad = isMobile ? "mobile-script" : "desktop-script";

const myScripts = [
  { name: "mobile-script", sources: ["https://example.com/mobile.js"] },
  { name: "desktop-script", sources: ["https://example.com/desktop.js"] }
];

$ls(myScripts.find(script => script.name === scriptToLoad));
```

### Scenario 4: Dynamically Loading Libraries

Demonstrate how to dynamically load libraries based on user actions:

```javascript
const loadExternalLibrary = (libraryName) => {
  const scripts = [ { name: libraryName, source: `https://example.com/${libraryName}.js` } ];
  $ls(scripts);
};

// Example usage
button.addEventListener("click", () => {
  loadExternalLibrary("my-library");
});
```

Explore more scenarios and use cases within our [Wiki](https://github.com/Mubarrat/scripts-loader/wiki) to harness the full potential of Scripts Loader!