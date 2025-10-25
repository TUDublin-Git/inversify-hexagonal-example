# SSM Parameter Store Adapter Usage Example

## Overview
The SSM Parameter Store adapter has been implemented following the hexagonal architecture pattern. Here's how to use it:

## Dependency Injection Usage

```typescript
import { container, TYPES } from "./src/container/inversify.config";
import IParameterStore from "./src/interfaces/parameterStoreIF";

// Get the parameter store instance from the container
const parameterStore = container.get<IParameterStore>(TYPES.ParameterStore);

// Use the parameter store to get a parameter value
async function getConfigValue() {
    const value = await parameterStore.getParameter("/myapp/database/url");
    console.log("Database URL:", value);
}
```

## Constructor Injection Example

```typescript
import { injectable, inject } from "inversify";
import IParameterStore from "../interfaces/parameterStoreIF";
import TYPES from "../container/types";

@injectable()
class MyService {
    constructor(
        @inject(TYPES.ParameterStore) private parameterStore: IParameterStore
    ) {}

    async initialize() {
        const apiKey = await this.parameterStore.getParameter("/myapp/api-key");
        // Use the API key...
    }
}
```

## Features
- Supports encrypted parameters (WithDecryption: true)
- Returns undefined if parameter is not found or error occurs
- Follows the same pattern as other adapters in the project
- Fully integrated with Inversify dependency injection