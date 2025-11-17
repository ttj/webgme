# CLAUDE.md - WebGME Codebase Guide for AI Assistants

**Version**: 2.48.0-beta
**Last Updated**: 2025-11-17
**Repository**: https://github.com/webgme/webgme

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Technology Stack](#technology-stack)
4. [Development Setup](#development-setup)
5. [Code Organization](#code-organization)
6. [Coding Conventions](#coding-conventions)
7. [Testing Strategy](#testing-strategy)
8. [Build System](#build-system)
9. [Extension System](#extension-system)
10. [Common Workflows](#common-workflows)
11. [Important Notes for AI Assistants](#important-notes-for-ai-assistants)

---

## Project Overview

**WebGME** (Web-based Generic Modeling Environment) is a collaborative web-based environment for creating Domain Specific Modeling Languages (DSMLs) and model-driven engineering tools.

### Key Characteristics

- **Client-Focused Repository**: This repo contains the full WebGME application with GUI
- **Server Core Dependency**: Server-side logic resides in `webgme-engine` package
- **Real-time Collaboration**: Each change is a micro-commit broadcast to all users
- **Extensible Architecture**: Plugins, visualizers, decorators, panels, and more
- **Meta-modeling Support**: Define modeling concepts via UML-based metamodels

### Architecture Pattern

```
┌─────────────────────────────────────┐
│   webgme (this repository)          │
│   - Full UI/Client Application      │
│   - Panels, Widgets, Decorators     │
│   - Layouts, Dialogs, Controls      │
└─────────────────┬───────────────────┘
                  │ depends on
                  ▼
┌─────────────────────────────────────┐
│   webgme-engine (dependency)        │
│   - Server-side Core Logic          │
│   - Storage, Authentication         │
│   - Plugin Execution Framework      │
└─────────────────────────────────────┘
```

---

## Repository Structure

### Top-Level Directory Layout

```
webgme/
├── src/client/              # ALL client-side source code (no server code here)
│   ├── js/                  # JavaScript modules (AMD/RequireJS)
│   ├── decorators/          # Visual decorators for nodes
│   ├── lib/                 # Third-party libraries
│   ├── bower_components/    # Bower dependencies
│   ├── cssfiles/            # Stylesheets
│   ├── fonts/               # Custom fonts (webgme-icons)
│   ├── assets/              # Static assets (SVGs, images)
│   └── dist/                # Built/compiled files
├── config/                  # Configuration files
│   ├── config.default.js    # Default configuration
│   ├── config.test.js       # Test environment config
│   ├── config.redis.js      # Multi-node setup
│   └── components.json      # Component-specific defaults
├── test/                    # Server/Node.js tests (Mocha)
├── test-karma/              # Browser tests (Karma)
├── utils/                   # Build scripts and utilities
├── docs/                    # Sphinx/RST documentation
├── typings/                 # TypeScript type definitions
│   └── webgme.d.ts          # Main type definitions file (163KB)
├── app.js                   # Main server entry point
├── webgme.js                # NPM module entry (exports webgme-engine)
├── package.json             # NPM dependencies and scripts
├── karma.conf.js            # Karma test configuration
├── .jshintrc                # JSHint linting rules
└── .jscsrc                  # JSCS code style rules
```

### Client Source Organization (src/client/js/)

```
src/client/js/
├── WebGME.js                    # Main application orchestrator
├── start.js                     # Bootstrap & dependency loading
├── Panels/                      # UI panel implementations (14 panels)
│   ├── ModelEditor/             # Main composition editor
│   ├── MetaEditor/              # Meta-modeling editor
│   ├── ObjectBrowser/           # Tree browser for hierarchy
│   ├── PropertyEditor/          # Property editing
│   ├── PartBrowser/             # Component palette
│   ├── Header/                  # Header panel
│   ├── FooterControls/          # Footer panel
│   ├── Visualizer/              # Visualizer container
│   ├── SetEditor/               # Set editing
│   ├── Crosscut/                # Crosscut view
│   ├── GraphViz/                # GraphViz visualization
│   ├── Grid/                    # Grid view
│   └── SplitPanel/              # Split panel container
├── Widgets/                     # Reusable UI widgets (19 widgets)
│   ├── DiagramDesigner/         # Main diagram widget
│   ├── TreeBrowser/             # Hierarchical tree view
│   ├── ModelEditor/             # Model editor widget
│   ├── MetaEditor/              # Meta editor widget
│   ├── DataGrid/                # Data grid widget
│   ├── ZoomWidget/              # Zoom controls
│   └── ...
├── Layouts/                     # Layout configurations
│   └── DefaultLayout/           # Default layout config (JSON-based)
├── Decorators/                  # Decorator manager
├── Dialogs/                     # Modal dialogs (16 types)
│   ├── Projects/                # Project management dialogs
│   ├── PluginConfig/            # Plugin configuration
│   ├── PluginResults/           # Plugin results display
│   ├── Merge/                   # Merge dialogs
│   └── ...
├── Controls/                    # UI controls
│   ├── ColorPicker/
│   ├── DropDownMenu/
│   └── ...
├── Utils/                       # Utility modules
├── PanelManager/                # Panel lifecycle management
├── LayoutManager/               # Layout orchestration
├── Toolbar/                     # Toolbar components
├── KeyboardManager/             # Keyboard shortcuts
├── DragDrop/                    # Drag and drop
├── Loader/                      # Loading indicators
├── RunningPluginsDrawer/        # Plugin execution UI
└── Visualizers.json             # Visualizer registry
```

### Decorator Directory Structure

```
src/client/decorators/
├── DefaultDecorator/
│   ├── DefaultDecorator.js                          # Main decorator
│   ├── DiagramDesigner/                             # DiagramDesigner context
│   │   └── DefaultDecorator.DiagramDesignerWidget.js
│   ├── PartBrowser/                                 # PartBrowser context
│   │   └── DefaultDecorator.PartBrowserWidget.js
│   └── Core/                                        # Core context (if needed)
├── MetaDecorator/
├── CircleDecorator/
├── ModelDecorator/
├── SVGDecorator/
└── DocumentDecorator/
```

---

## Technology Stack

### Backend (via webgme-engine)

- **Node.js** (>=4.0.0, recommended: 16.x or 18.x LTS)
- **MongoDB** (>=2.6) - Database storage
- **Redis** (optional) - For multi-node deployments
- **Express** - Web framework
- **Git** - Must be available in PATH

### Frontend

#### Core Libraries

- **RequireJS** (2.3.6) - AMD module loader (CRITICAL: all client code uses AMD)
- **jQuery** (3.3.1) + jQuery UI (1.12.1) - DOM manipulation and UI
- **Backbone** (1.3.3) + Underscore (1.9.1) - MVC framework
- **Angular** (1.3.15) + Angular Bootstrap - For specific components
- **Bootstrap** (3.3.7) - CSS framework
- **Q** (1.5.1) - Promises library

#### Visualization & Graphics

- **D3** (3.5.17) - Data visualization
- **Raphaël** - SVG graphics library
- **jQuery Fancytree** (2.30.1) - Tree widget

#### Editors & UI Components

- **CodeMirror** (5.19.0) - Code editor
- **EpicEditor** (0.2.3) - Markdown editor
- **Spectrum** (1.8.0) - Color picker

#### Utilities

- **Moment.js** (2.22.2) - Date/time handling
- **JSZip** (3.1.5) - ZIP file handling
- **Font Awesome** (4.7.0) - Icons
- **Raven.js** (3.26.2) - Error reporting (Sentry integration)

### Build & Testing

- **Mocha** (^6.0.0) - Test framework (Node tests)
- **Chai** (^4.3.8) - Assertion library
- **Karma** (^6.4.2) - Browser test runner
  - karma-mocha, karma-chai
  - karma-chrome-launcher, karma-firefox-launcher
  - karma-coverage, karma-requirejs
- **JSHint** (^2.12.0) - JavaScript linting
- **JSCS** (^3.0.7) - Code style checking
- **TypeScript** (^5.4.2) - Type definitions compilation
- **Bower** (1.8.14) - Frontend package management
- **RequireJS Optimizer** - Build bundling

---

## Development Setup

### Prerequisites

1. **Node.js** (version 16.x or 18.x recommended)
2. **MongoDB** (version 2.6 or higher)
3. **Git** (must be in PATH)
4. **Redis** (only for multi-node deployments)

### Initial Setup

```bash
# Clone the repository
git clone https://github.com/webgme/webgme.git
cd webgme

# Install dependencies
npm install  # This runs postinstall.js and bower install automatically

# Start MongoDB (example using Docker)
docker run --name my-mongo -d -p 27017:27017 mongo:4.4

# Start the WebGME server
npm start

# Server will start on http://127.0.0.1:8888/
```

### Development Tools

```bash
# Run tests
npm test                 # Node.js tests with Mocha
npm run test_browser     # Browser tests with Karma (Firefox)
npm run test_ci          # CI tests with timeout

# Build
npm run build            # Build distribution files
npm run compile          # Compile TypeScript definitions

# Development server with auto-restart (requires nodemon)
node node_modules/nodemon/bin/nodemon.js src/bin/start_server.js
```

### Configuration

Configuration files are located in `/home/user/webgme/config/`:

- `config.default.js` - Default configuration (extends webgme-engine config)
- `config.test.js` - Test environment overrides
- `config.redis.js` - Redis/multi-node configuration
- `components.json` - Component-specific settings

Environment variable `NODE_ENV` selects config file: `config.%NODE_ENV%.js`

### API Documentation

When server is running, visit: `http://localhost:8888/api` or `http://localhost:8888/developer/api`

---

## Code Organization

### Module Pattern (AMD with RequireJS)

**CRITICAL**: ALL client-side code uses AMD module pattern with RequireJS.

#### Standard Module Template

```javascript
/*globals define, WebGMEGlobal, $*/  // Declare all globals at top
/*jshint browser: true*/              // Environment declaration

/**
 * @author username / https://github.com/username
 */

define([
    'dependency1',
    'js/Constants',
    'css!./styles/MyModule.css'      // CSS can be loaded via require-css plugin
], function (Dependency1, CONSTANTS) {
    'use strict';                     // Always use strict mode

    var MyModule,
        PRIVATE_CONSTANT = 'value';

    MyModule = function (params) {
        // Constructor
        this._client = params.client;
        this._initialize();
    };

    MyModule.prototype._initialize = function () {
        var self = this;
        // Private method pattern using 'self' for closure
    };

    MyModule.prototype.publicMethod = function () {
        // Public API
    };

    return MyModule;
});
```

#### Panel Pattern

Panels inherit from `PanelBase` or `PanelBaseWithHeader`:

```javascript
define([
    'js/PanelBase/PanelBaseWithHeader',
    'js/Widgets/SomeWidget/SomeWidget'
], function (PanelBaseWithHeader, SomeWidget) {
    'use strict';

    var MyPanel,
        __parent__ = PanelBaseWithHeader;

    MyPanel = function (layoutManager, params) {
        var options = {};
        options[PanelBaseWithHeader.OPTIONS.LOGGER_INSTANCE_NAME] = 'MyPanel';

        // Call parent constructor
        __parent__.apply(this, [options, layoutManager]);

        this._client = params.client;
        this._initialize();
    };

    // Inherit from parent using Underscore.js extend
    _.extend(MyPanel.prototype, __parent__.prototype);

    MyPanel.prototype._initialize = function () {
        // Initialize UI
    };

    return MyPanel;
});
```

#### Decorator Pattern

Decorators adapt to different contexts (DiagramDesigner, PartBrowser, Core):

```javascript
define([
    'js/Decorators/DecoratorBase',
    './DiagramDesigner/MyDecorator.DiagramDesignerWidget',
    './PartBrowser/MyDecorator.PartBrowserWidget'
], function (DecoratorBase, DDWidget, PBWidget) {
    'use strict';

    var MyDecorator = function (params) {
        DecoratorBase.call(this, params);
        this.initializeSupportedWidgetMap();
    };

    _.extend(MyDecorator.prototype, DecoratorBase.prototype);

    MyDecorator.prototype.initializeSupportedWidgetMap = function () {
        this.supportedWidgetMap = {
            'DiagramDesigner': DDWidget,
            'PartBrowser': PBWidget
            // 'Core': CoreWidget  // If needed
        };
    };

    return MyDecorator;
});
```

### Global Objects

- **WebGMEGlobal** - Global application state and utilities
- **$** - jQuery
- **_** - Underscore.js
- **CONSTANTS** - Application constants (from `js/Constants.js`)

### State Management

- **Client Object**: Singleton client handles all server communication
- **StateManager**: Utility for managing application state
- **WebGMEGlobal.State**: Global state object

### RequireJS Path Configuration

Paths are configured in `src/client/js/start.js`:

```javascript
requirejs.config({
    baseUrl: '/base/src/client',
    paths: {
        'js': './js',
        'decorators': './decorators',
        'panels': './js/Panels',
        'widgets': './js/Widgets',
        'client': 'node_modules/webgme-engine/src/client',
        // ... more paths
    }
});
```

---

## Coding Conventions

### JSHint Rules (.jshintrc)

```json
{
  "esnext": true,           // Allow ES6 features
  "bitwise": true,          // Prohibit bitwise operators
  "camelcase": true,        // Enforce camelCase naming
  "curly": true,            // Require curly braces
  "eqeqeq": true,           // Use === and !==
  "indent": 4,              // 4-space indentation
  "quotmark": "single",     // Single quotes for strings
  "strict": true,           // Require 'use strict'
  "undef": true,            // No undeclared variables
  "unused": true            // No unused variables
}
```

### JSCS Rules (.jscsrc)

```json
{
  "validateIndentation": 4,              // 4-space indentation
  "maximumLineLength": 120,              // Max 120 characters per line
  "requireCurlyBraces": true,            // Always use {} for blocks
  "requireSpaceAfterKeywords": true,
  "requireLineBreakAfterVariableAssignment": true,
  "disallowMixedSpacesAndTabs": true,
  "disallowQuotedKeysInObjects": true,   // No quotes on object keys
  "requireCommaBeforeLineBreak": true
}
```

### File Headers

Every file MUST start with:

```javascript
/*globals define, WebGMEGlobal, $*/  // List ALL globals used
/*jshint browser: true*/              // For browser code
// OR
/*jshint node: true*/                 // For Node.js code
// OR
/*jshint node: true, mocha: true*/    // For test files

/**
 * @author username / https://github.com/username
 */
```

### Naming Conventions

- **Variables/Functions**: camelCase (`myVariable`, `myFunction`)
- **Constants**: UPPER_SNAKE_CASE (`MY_CONSTANT`, `MAX_VALUE`)
- **Classes**: PascalCase (`MyClass`, `ObjectBrowser`)
- **Private methods**: Prefix with `_` (`this._privateMethod`)
- **Parent reference**: `__parent__` (double underscore)

### Code Style

1. **Indentation**: 4 spaces (NO tabs)
2. **Quotes**: Single quotes for strings (`'string'`)
3. **Semicolons**: Always use semicolons
4. **Line Length**: Maximum 120 characters
5. **Braces**: Always use curly braces for blocks
6. **Strict Mode**: Always include `'use strict';`
7. **Variable Declaration**: One `var` per variable, with line breaks

```javascript
// GOOD
var self = this,
    myVar = 10,
    anotherVar = 'hello';

// BAD
var myVar = 10, anotherVar = 'hello';
```

8. **Comparison**: Use `===` and `!==` (not `==` or `!=`)
9. **Object Keys**: No quotes unless necessary

```javascript
// GOOD
var obj = {name: 'value', age: 25};

// BAD
var obj = {'name': 'value', 'age': 25};
```

### Comments and Documentation

Use JSDoc syntax for documentation:

```javascript
/**
 * Description of function
 * @param {String} param1 - Description
 * @param {Object} param2 - Description
 * @param {Number} [optionalParam] - Optional parameter
 * @returns {Boolean} Description of return value
 */
MyClass.prototype.myMethod = function (param1, param2, optionalParam) {
    // Implementation
};
```

---

## Testing Strategy

### Test Organization

#### Server Tests (Mocha + Node.js)

- **Location**: `/home/user/webgme/test/`
- **Framework**: Mocha with Chai assertions
- **Run**: `npm test` or `npm run test_ci`

Structure:
```
test/
├── _globals.js           # Test utilities and fixtures
├── webgme.spec.js        # Main API tests
├── server/               # Server-specific tests
└── config/               # Configuration tests
```

Test template:
```javascript
/*jshint node: true, mocha: true*/

var testFixture = require('./_globals');

describe('MyModule', function () {
    'use strict';

    var gmeConfig = testFixture.getGmeConfig(),
        expect = testFixture.expect,
        Q = testFixture.Q;

    before(function (done) {
        // Setup
        done();
    });

    after(function (done) {
        // Teardown
        done();
    });

    it('should do something', function (done) {
        // Test implementation
        expect(true).to.equal(true);
        done();
    });
});
```

#### Browser Tests (Karma)

- **Location**: `/home/user/webgme/test-karma/`
- **Framework**: Karma + Mocha + Chai
- **Run**: `npm run test_browser`
- **Browsers**: Chrome, Firefox, Safari (configurable)
- **Timeout**: 10 seconds (increased from default 2s)

Structure:
```
test-karma/
├── test-main.js          # RequireJS test configuration
├── api/                  # Client API tests
└── js/                   # Client-side module tests
```

Test template:
```javascript
/*globals requirejs, describe, it, before, after, expect*/

describe('ClientModule', function () {
    'use strict';

    var Client,
        MyModule;

    before(function (done) {
        requirejs([
            'client/client',
            'js/MyModule'
        ], function (Client_, MyModule_) {
            Client = Client_;
            MyModule = MyModule_;
            done();
        });
    });

    it('should work in browser', function () {
        expect(MyModule).to.exist;
    });
});
```

#### Karma Configuration Highlights

From `karma.conf.js`:
- Starts webgme server before tests
- Imports seed projects for testing
- Proxies API calls to running server
- Coverage reporting enabled
- RequireJS module loading

### Running Tests

```bash
# All server tests
npm test

# CI tests (with dot reporter, 10s timeout)
npm run test_ci

# Browser tests (Firefox)
npm run test_browser

# With debug output (examples for Windows, adapt for Unix)
set DEBUG=gme:* & npm test
set DEBUG=gme:*plugin* & npm test
set DEBUG=gme:*storage*,superagent* & npm test

# Unix equivalent
DEBUG=gme:* npm test
```

### Test Coverage

```bash
npm run test_cover  # Generates coverage report under /coverage directory
```

---

## Build System

### Build Scripts

Located in `/home/user/webgme/utils/build/`:

- `dist/build.js` - Main build script using RequireJS optimizer
- Bundles client-side code for production
- Minifies JavaScript and CSS

### Build Process

```bash
npm run build  # Runs: node ./utils/build/dist/build.js
```

The build:
1. Uses RequireJS optimizer (r.js)
2. Bundles modules into optimized files
3. Maps webgme-engine paths to local paths
4. Excludes common libraries (marked as 'empty:')
5. Includes CSS via require-css plugin
6. Outputs to `src/client/dist/`

### NPM Scripts Reference

```json
{
  "start": "node app.js",                          // Start server
  "build": "node ./utils/build/dist/build.js",     // Build distribution
  "compile": "tsc -p ./typings",                   // Compile TypeScript
  "bower": "bower install",                        // Install bower deps
  "postinstall": "node ./utils/postinstall.js",    // Auto-run after npm install
  "prepublishOnly": "node ./utils/prepublish.js",  // Pre-publish validation
  "test": "mocha --recursive test",                // Run tests
  "test_ci": "mocha -R dot --timeout 10000 --recursive test",
  "test_browser": "karma start karma.conf.js --browsers Firefox --single-run",
  "tsdocs": "typedoc --out typed_docs ..."         // Generate TS docs
}
```

### Pre/Post Install Hooks

- **postinstall.js**: Runs `bower install` and other setup tasks
- **prepublish.js**: Validates package before publishing to npm

---

## Extension System

WebGME provides multiple extension points for customization:

### Extension Types

1. **Plugins** - Model interpretation (code generation, analysis)
   - Location: Configured via `config.plugin.basePaths`
   - [Documentation](https://github.com/webgme/webgme/wiki/GME-Plugins)

2. **Visualizers** - Custom visualization components
   - Location: `src/client/js/Panels/`
   - Registry: `src/client/js/Visualizers.json`
   - Pattern: Panel + Widget architecture

3. **Decorators** - Node visual customization
   - Location: `src/client/decorators/`
   - Configured: `config.visualization.decoratorPaths`
   - Contexts: DiagramDesigner, PartBrowser, Core

4. **Layouts** - UI layout customization
   - Location: `src/client/js/Layouts/`
   - Format: JSON-based configuration
   - Example: `DefaultLayout/DefaultLayoutConfig.json`

5. **AddOns** - Continuous model interpretation
   - [Documentation](https://github.com/webgme/webgme/wiki/GME-Add-Ons)

6. **Rest Routers** - Custom REST API endpoints
   - [Documentation](https://github.com/webgme/webgme/wiki/REST-Routers)

7. **Constraints** - Custom validation rules
   - [Documentation](https://github.com/webgme/webgme/wiki/GME-Constraints)

8. **Webhooks** - External event emitting
   - [Documentation](https://github.com/webgme/webgme/wiki/GME-WebHooks)

9. **Executor** - Job execution framework
   - [Documentation](https://github.com/webgme/webgme/wiki/GME-Executor-Framework)

### Creating Extensions

**Recommended**: Use [webgme-cli](https://github.com/webgme/webgme-cli) for generating boilerplate:

```bash
npm install -g webgme-cli

# Create new plugin
webgme new plugin MyPlugin

# Create new visualizer
webgme new viz MyVisualizer

# Create new decorator
webgme new decorator MyDecorator
```

### Visualizer Registry Example

From `src/client/js/Visualizers.json`:

```json
[
  {
    "id": "ModelEditor",
    "title": "Model Editor",
    "panel": "js/Panels/ModelEditor/ModelEditorPanel",
    "DEBUG_ONLY": false
  },
  {
    "id": "MetaEditor",
    "title": "Meta Editor",
    "panel": "js/Panels/MetaEditor/MetaEditorPanel",
    "DEBUG_ONLY": false
  }
]
```

### Component Configuration

Components can have hierarchical settings in `config/components.json`:

```json
{
  "MyPanel": {
    "defaultSetting": "value"
  }
}
```

Settings resolution: Global → Project Kind → Project ID

---

## Common Workflows

### Adding a New Panel

1. Create directory: `src/client/js/Panels/MyPanel/`
2. Create panel file: `MyPanel.js`
3. Create control file: `MyPanelControl.js` (if needed)
4. Add stylesheet: `styles/MyPanel.css`
5. Register in `Visualizers.json`
6. Add to layout configuration if default

Example structure:
```javascript
// MyPanel.js
define([
    'js/PanelBase/PanelBaseWithHeader',
    './MyPanelControl'
], function (PanelBaseWithHeader, MyPanelControl) {
    'use strict';

    var MyPanel,
        __parent__ = PanelBaseWithHeader;

    MyPanel = function (layoutManager, params) {
        var options = {};
        options[PanelBaseWithHeader.OPTIONS.LOGGER_INSTANCE_NAME] = 'MyPanel';
        __parent__.apply(this, [options, layoutManager]);
        this._initialize();
    };

    _.extend(MyPanel.prototype, __parent__.prototype);

    MyPanel.prototype._initialize = function () {
        // Initialize panel
    };

    return MyPanel;
});
```

### Adding a New Decorator

1. Create directory: `src/client/decorators/MyDecorator/`
2. Create main file: `MyDecorator.js`
3. Create context widgets:
   - `DiagramDesigner/MyDecorator.DiagramDesignerWidget.js`
   - `PartBrowser/MyDecorator.PartBrowserWidget.js`
4. Add stylesheet: `styles/MyDecorator.css`
5. Configuration auto-discovers from `config.visualization.decoratorPaths`

### Adding a New Widget

1. Create directory: `src/client/js/Widgets/MyWidget/`
2. Create widget file: `MyWidget.js`
3. Add stylesheet: `styles/MyWidget.css`
4. Import in parent panel or component

### Updating Configuration

1. Edit `config/config.default.js` for app-wide settings
2. Edit `config/components.json` for component-specific settings
3. Use environment-specific configs: `config.test.js`, `config.redis.js`

### Running Development Server

```bash
# Standard start
npm start

# With auto-restart on file changes (requires nodemon)
node node_modules/nodemon/bin/nodemon.js app.js

# With debug output
DEBUG=gme:* npm start
```

### Debugging

#### Client-Side Debugging

1. Open browser DevTools
2. Source maps available for debugging
3. Check `WebGMEGlobal.debug` for debug mode
4. Use browser's debugger statement

#### Server-Side Debugging

```bash
# Enable debug output
DEBUG=gme:* npm start

# Specific modules
DEBUG=gme:*storage* npm start
DEBUG=gme:*plugin* npm start

# Node.js inspector
node --inspect app.js
```

### Working with TypeScript Definitions

```bash
# Compile TypeScript definitions
npm run compile

# Generate TypeScript documentation
npm run tsdocs  # Output: typed_docs/
```

Main type definitions: `typings/webgme.d.ts`

---

## Important Notes for AI Assistants

### Critical Architecture Understanding

1. **Client-Server Split**: This repository is CLIENT-FOCUSED
   - Server logic lives in `webgme-engine` dependency
   - Do NOT create server-side code in this repo
   - Only client-side UI components belong here

2. **AMD Modules Everywhere**: ALL client code uses RequireJS/AMD
   - Never use ES6 modules (`import`/`export`) in client code
   - Always use `define([...], function(...) { ... })`
   - Respect existing module patterns

3. **Inheritance Pattern**: Uses Underscore.js extend, not ES6 classes
   ```javascript
   _.extend(ChildClass.prototype, ParentClass.prototype);
   ```

4. **Global Declarations**: Always declare globals at file top
   ```javascript
   /*globals define, WebGMEGlobal, $, _*/
   ```

5. **Strict Mode**: ALWAYS include `'use strict';` in every module

### File Modifications

1. **Prefer Editing Over Creating**: ALWAYS edit existing files rather than creating new ones
2. **Follow Existing Patterns**: Match the coding style of surrounding code
3. **Respect Directory Structure**: Don't reorganize; follow established structure
4. **File Headers Required**: Every file needs jshint comments and author JSDoc

### Code Style Enforcement

1. **4-Space Indentation**: Not tabs, exactly 4 spaces
2. **Single Quotes**: Use `'string'` not `"string"`
3. **120 Character Limit**: Keep lines under 120 characters
4. **No Unused Variables**: JSHint will fail on unused vars
5. **camelCase Naming**: Enforced by JSHint
6. **Line Breaks After Var Assignment**: Required by JSCS

### Testing Requirements

1. **Add Tests for New Features**: Don't skip tests
2. **Browser Tests for Client Code**: Use Karma tests for UI
3. **Server Tests for Node Code**: Use Mocha tests
4. **Run Tests Before Committing**: `npm test` and `npm run test_browser`

### Common Pitfalls

1. **Don't Use ES6 Imports**: Client code is AMD, not ES6 modules
2. **Don't Modify package.json Version**: Maintainers handle versioning
3. **Don't Skip Lint Checks**: Configure editor with `.jshintrc` and `.jscsrc`
4. **Don't Create Server Code**: Use webgme-engine APIs instead
5. **Don't Mix Tabs and Spaces**: Use 4 spaces consistently
6. **Don't Use Double Quotes**: Single quotes only
7. **Don't Forget 'use strict'**: Required in every module
8. **Don't Skip File Headers**: `/*globals*/` and `/*jshint*/` required

### When Working on This Codebase

**Always:**
- Use AMD module pattern with RequireJS
- Follow JSHint and JSCS rules strictly
- Maintain 4-space indentation
- Use single quotes for strings
- Include 'use strict' in every module
- Declare all globals at file top
- Add JSDoc comments for public APIs
- Write tests for new functionality
- Check existing code for patterns before implementing

**Never:**
- Create server-side code (it belongs in webgme-engine)
- Use ES6 modules in client code
- Mix tabs and spaces
- Use double quotes for strings
- Skip linting rules
- Modify the version in package.json
- Create files unless absolutely necessary

### Extension Development

When adding extensions:

1. **Use webgme-cli**: Generates correct boilerplate
2. **Follow Naming Conventions**: Match existing extension names
3. **Register in Configuration**: Add to appropriate config section
4. **Auto-Discovery**: Most extensions are auto-discovered from base paths
5. **Context Awareness**: Decorators must support multiple contexts

### Configuration Hierarchy

Settings resolution order:
1. Global defaults (`config.default.js`)
2. Environment overrides (`config.%NODE_ENV%.js`)
3. Component defaults (`components.json`)
4. Project-kind specific
5. Project-ID specific

### Debugging Tips

1. **Client Issues**: Use browser DevTools, check `WebGMEGlobal` object
2. **Server Issues**: Use `DEBUG=gme:*` environment variable
3. **Module Loading**: Check RequireJS network tab for 404s
4. **Test Failures**: Run individual test files for faster debugging

### Performance Considerations

1. **RequireJS Loading**: Be mindful of module dependencies
2. **DOM Manipulation**: Use jQuery efficiently, minimize reflows
3. **Event Listeners**: Clean up listeners in destroy methods
4. **Memory Leaks**: Always unbind events and clear references

### Documentation Resources

- **README.md**: Getting started guide
- **CONTRIBUTING.md**: Development guidelines
- **config/README.md**: Configuration reference
- **docs/**: Sphinx documentation
- **API Docs**: Available at `/api` when server running
- **Wiki**: https://github.com/webgme/webgme/wiki

### Git Workflow

1. Fork the repository
2. Create a feature branch
3. Make changes following conventions
4. Add tests
5. Run all tests: `npm test && npm run test_browser`
6. Submit pull request to master branch

---

## Version Information

- **Current Version**: 2.48.0-beta
- **webgme-engine Version**: 2.29.0
- **Node.js Version**: >=4.0.0 (CI: 16.x, 18.x)
- **License**: MIT
- **Homepage**: http://github.com/webgme/webgme

## Additional Resources

- **Repository**: https://github.com/webgme/webgme
- **Documentation**: https://webgme.readthedocs.io/
- **Public Deployment**: https://webgme.org
- **CLI Tool**: https://github.com/webgme/webgme-cli
- **Engine Repo**: https://github.com/webgme/webgme-engine
- **Issues**: https://github.com/webgme/webgme/issues

---

**Last Updated**: 2025-11-17
**For Questions**: Open an issue at https://github.com/webgme/webgme/issues
