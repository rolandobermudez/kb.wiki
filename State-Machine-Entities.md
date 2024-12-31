# Entities

## State Machine Module Entity Definitions
Download the entity definitions in XML format:  
- [Latest](#)
- [v6.5.17-RELEASE](#)
- [v6.5.16-RELEASE](#)
- [v6.5.15-RELEASE](#)
- [v6.5.14-RELEASE](#)
- [v6.5.13-RELEASE](#)

---

## StateMachine
A `StateMachine` represents a finite state machine definition.

### Metadata
- **Abstract**: No  
- **Loadable**: No  
- **Auditable**: Yes  
- **Root**: Yes  
- **Scope**: Internal  
- **Module**: State Machine  
- **Actions**: create, read, update, delete, execute, debug  
- **Deprecated**: No  
- **Vertex**: StateMachine  
- **API**: Undefined  
- **Config**: No  
- **Endpoint**: `state-machine.$cbe-version.StateMachine`  

### Properties
1. **`id`**  
   - Type: `string`  
   - Key: Yes  
   - Error Code: `-80000`  

2. **`name`**  
   - Type: `string`  
   - Required: Yes  
   - Unique: Yes  
   - Error Code: `-80001`  
   - Max Length: 255  

3. **`description`**  
   - Type: `string`  
   - Error Code: `-80002`  
   - Max Length: 1024  

4. **`definition`**  
   - Type: `object`  
   - Required: Yes  
   - Error Code: `-80003`  

### Collections
- **`triggers`**  
  - Edge: Undefined  
  - Cardinality: One-to-Many  
  - Entity: `Trigger`  
  - Error Code: `-80004`  

### Indexes
- **`i1`**  
  - Properties: `name`  
  - Unique: Yes  

---

## StateMachineInstance
A `StateMachineInstance` represents an execution instance of a finite state machine.

### Metadata
- **Abstract**: No  
- **Loadable**: Yes  
- **Auditable**: Yes  
- **Root**: Yes  
- **Scope**: Internal  
- **Module**: State Machine  
- **Actions**: create, read, update, delete, execute, debug, stop  
- **Deprecated**: No  
- **Vertex**: StateMachineInstance  
- **API**: Undefined  
- **Config**: No  
- **Endpoint**: `state-machine.$cbe-version.StateMachineInstance`  

### Properties
1. **`id`**  
   - Type: `string`  
   - Key: Yes  
   - Error Code: `-80100`  

2. **`name`**  
   - Type: `string`  
   - Required: Yes  
   - Error Code: `-80101`  
   - Max Length: 255  

3. **`definition`**  
   - Type: `object`  
   - Required: Yes  
   - Readonly: Yes  
   - Error Code: `-80102`  

4. **`input`**  
   - Type: `any`  
   - Error Code: `-80103`  

5. **`result`**  
   - Type: `any`  
   - Error Code: `-80104`  

6. **`status`**  
   - Type: `string`  
   - Required: Yes  
   - Readonly: Yes  
   - Error Code: `-80105`  
   - Allowed Values: `initialized`, `running`, `suspended`, `stopped`, `completed`, `error`, `debugging`  

7. **`lock`**  
   - Type: `long`  
   - Required: Yes  
   - Readonly: Yes  
   - Error Code: `-80106`  
   - Since: 6.5.6  
   - Module: State Machine Runtime  

### References
- **`parent`**  
  - Cardinality: Many-to-One  
  - Edge: `HAS_PARENT_STATE`  
  - Entity: `StateMachineInstanceState`  
  - Error Code: `-80107`  

### Collections
- **`states`**  
  - Edge: Undefined  
  - Cardinality: One-to-Many  
  - Entity: `StateMachineInstanceState`  
  - Error Code: `-80108`  

---

## StateMachineInstanceLogEvents
A `StateMachineInstanceLogEvents` stores the logging information for a `StateMachineInstance`.

### Metadata
- **Abstract**: No  
- **Loadable**: No  
- **Auditable**: No  
- **Root**: Yes  
- **Scope**: Internal  
- **Deprecated**: No  
- **Vertex**: StateMachineInstanceLogEvents  
- **API**: Undefined  
- **Config**: No  

### Properties
1. **`id`**  
   - Type: `string`  
   - Key: Yes  
   - Error Code: `-80500`  

2. **`timestamp`**  
   - Type: `datetime`  
   - Required: Yes  
   - Readonly: Yes  
   - Error Code: `-80501`  

3. **`log`**  
   - Type: `array`  
   - Required: Yes  
   - Readonly: Yes  
   - Error Code: `-80502`  

### References
- **`owner`**  
  - Cardinality: Many-to-One  
  - Edge: `HAS_LOG_EVENTS`  
  - Entity: `StateMachineInstance`  
  - Required: Yes  
  - Reverse: Yes  
  - Readonly: Yes  

### Indexes
- **`i1`**  
  - Properties: `timestamp`  
---

## StateMachineInstanceState
A `StateMachineInstanceState` represents a state of a finite state machine instance.

### Metadata
- **Abstract**: No  
- **Loadable**: Yes  
- **Auditable**: No  
- **Root**: No  
- **Scope**: Internal  
- **Deprecated**: No  
- **Vertex**: StateMachineInstanceState  
- **API**: Undefined  
- **Config**: No  

### Properties
1. **`id`**  
   - Type: `string`  
   - Key: Yes  
   - Error Code: `-80200`  

2. **`index`**  
   - Type: `long`  
   - Required: Yes  
   - Error Code: `-80201`  

3. **`name`**  
   - Type: `string`  
   - Error Code: `-80202`  
   - Max Length: 255  

4. **`type`**  
   - Type: `string`  
   - Error Code: `-80203`  
   - Max Length: 50  

5. **`input`**  
   - Type: `any`  
   - Error Code: `-80204`  

6. **`context`**  
   - Type: `object`  
   - Error Code: `-80205`  

7. **`stateContext`**  
   - Type: `any`  
   - Readonly: Yes  
   - Error Code: `-80206`  
   - Since: 6.5.6  
   - Module: State Machine Runtime  

8. **`restarted`**  
   - Type: `boolean`  
   - Readonly: Yes  
   - Error Code: `-80207`  
   - Since: 6.5.24  

### Indexes
- **`i1`**  
  - Properties: `index`  

---

## StateMachineInstanceStateEvent
A `StateMachineInstanceStateEvent` represents an event of a finite state machine instance.

### Metadata
- **Abstract**: No  
- **Loadable**: No  
- **Auditable**: No  
- **Root**: Yes  
- **Scope**: Internal  
- **Deprecated**: No  
- **Vertex**: StateMachineInstanceStateEvent  
- **API**: Undefined  
- **Config**: No  

### Properties
1. **`id`**  
   - Type: `string`  
   - Key: Yes  
   - Error Code: `-80300`  

2. **`stateId`**  
   - Type: `string`  
   - Required: Yes  
   - Readonly: Yes  
   - Error Code: `-80301`  

3. **`checkpoint`**  
   - Type: `string`  
   - Required: Yes  
   - Readonly: Yes  
   - Error Code: `-80302`  

4. **`index`**  
   - Type: `long`  
   - Required: Yes  
   - Readonly: Yes  
   - Error Code: `-80303`  

5. **`retryIndex`**  
   - Type: `long`  
   - Required: Yes  
   - Readonly: Yes  
   - Error Code: `-80304`  

6. **`data`**  
   - Type: `object`  
   - Required: Yes  
   - Readonly: Yes  
   - Error Code: `-80305`  

7. **`status`**  
   - Type: `string`  
   - Required: Yes  
   - Readonly: Yes  
   - Error Code: `-80305`  

### Indexes
- **`i1`**  
  - Properties: `stateId`, `checkpoint`, `index`, `retryIndex`  
  - Unique: Yes  

- **`i2`**  
  - Properties: `stateId`, `checkpoint`, `retryIndex`  

- **`i3`**  
  - Properties: `stateId`  

---

## Trigger
A `Trigger` represents an event that will prompt the execution of the associated `StateMachine`.

### Metadata
- **Abstract**: No  
- **Loadable**: No  
- **Auditable**: No  
- **Root**: No  
- **Scope**: Internal  
- **Deprecated**: No  
- **Vertex**: Trigger  
- **API**: Undefined  
- **Config**: No  

### Properties
1. **`id`**  
   - Type: `string`  
   - Key: Yes  
   - Error Code: `-80400`  

2. **`type`**  
   - Type: `string`  
   - Required: Yes  
   - Readonly: Yes  
   - Error Code: `-80401`  
   - Allowed Values: `scheduled`, `notification`  

3. **`data`**  
   - Type: `any`  
   - Readonly: Yes  
   - Error Code: `-80402`  

4. **`path`**  
   - Type: `string`  
   - Readonly: Yes  
   - Error Code: `-80403`  

5. **`notification`**  
   - Type: `object`  
   - Readonly: Yes  
   - Error Code: `-80404`  

6. **`schedule`**  
   - Type: `object`  
   - Readonly: Yes  
   - Error Code: `-80405`  
