`This XML file does not appear to have any style information associated with it. The document tree is shown below.
<entities xmlns="http://connexbe.com/entity.xsd" package="com.connexbe.statemachine">
<!--  StateMachine  -->
<entity name="StateMachine" auditable="true" module="State Machine" actions="create read update delete execute debug" root="true" scope="internal" endpoint="state-machine.$cbe-version.StateMachine">
<description> A StateMachine represents a finite state machine definition. </description>
<property name="id" type="string" key="true" code="-80000"> The unique instance identifier. </property>
<property name="name" type="string" required="true" unique="true" max-length="255" code="-80001"> The name of the state machine. </property>
<property name="description" type="string" max-length="1024" code="-80002"> An optional description for the state machine. </property>
<property name="definition" type="object" required="true" code="-80003"> The state machine definition. </property>
<collection name="triggers" label="HAS_TRIGGER" cardinality="one-to-many" entityRef="Trigger" code="-80004"> The triggers that determine when the state machine is executed. </collection>
<index name="i1" properties="name" unique="tenant"/>
</entity>
<!--  StateMachineInstance  -->
<entity name="StateMachineInstance" auditable="true" loadable="true" module="State Machine" actions="create read update delete execute debug stop" root="true" scope="internal" endpoint="state-machine.$cbe-version.StateMachineInstance">
<description> A StateMachineInstance represents an execution instance of a finite state machine. </description>
<property name="id" type="string" key="true" code="-80100"> The unique instance identifier. </property>
<property name="name" type="string" required="true" max-length="255" code="-80101"> The name of the state machine instance. </property>
<property name="definition" type="object" required="true" readonly="true" code="-80102"> The state machine definition which is being executed. </property>
<property name="input" type="any" hidden="true" code="-80103"> The input data of the state machine execution. </property>
<property name="result" type="any" hidden="true" code="-80104"> The result data of the state machine execution. </property>
<property name="status" type="string" required="true" readonly="true" values="initialized running suspended stopped completed error debugging" code="-80105"> The status of the state machine execution. </property>
<property name="lock" type="long" required="true" readonly="true" module="State Machine Runtime" since="6.5.6" code="-80106"> The lock timestamp of the state execution. This field is internal to the State Machine execution. </property>
<reference name="parent" edge="HAS_PARENT_STATE" cardinality="many-to-one" entityRef="StateMachineInstanceState" code="-80107"> The parent state that executed the state machine instance. </reference>
<collection name="states" label="HAS_STATE" cardinality="one-to-many" entityRef="StateMachineInstanceState" code="-80108"> The states of the definition which is being executed. </collection>
</entity>
<!--  StateMachineInstanceLogEvents  -->
<entity name="StateMachineInstanceLogEvents" root="true" scope="internal">
<description> A StateMachineInstanceLogEvents stores the logging information for a StateMachineInstance. </description>
<property name="id" type="string" key="true" code="-80500"> The unique instance identifier. </property>
<property name="timestamp" type="datetime" readonly="true" required="true" code="-80501"> The timestamp of the log event. </property>
<property name="log" type="array" readonly="true" required="true" code="-80502"> The log event data. </property>
<reference name="owner" edge="HAS_LOG_EVENTS" entityRef="StateMachineInstance" cardinality="many-to-one" required="true" readonly="true" reverse="true"> The StateMachineInstance that owns the log events. </reference>
<index name="i1" properties="timestamp"/>
</entity>
<!--  StateMachineInstanceState  -->
<entity name="StateMachineInstanceState" loadable="true" scope="internal">
<description> A StateMachineInstanceState represents a state of a finite state machine instance. </description>
<property name="id" type="string" key="true" code="-80200"> The unique instance identifier. </property>
<property name="index" type="long" required="true" code="-80201"> The index of the state in execution order. </property>
<property name="name" type="string" max-length="255" code="-80202"> The name of the state. </property>
<property name="type" type="string" max-length="50" code="-80203"> The type of state. </property>
<property name="input" type="any" hidden="true" code="-80204"> The input data of the state. </property>
<property name="context" type="object" code="-80205"> The context data of the state. </property>
<property name="stateContext" type="any" readonly="true" module="State Machine Runtime" since="6.5.6" hidden="true" code="-80206"> The state context data of the state. This field is internal to the State Machine module. </property>
<property name="restarted" type="boolean" readonly="true" since="6.5.24" code="-80207"> Indicates whether the state was restarted into another state in the same state machine instance. </property>
<index name="i1" properties="index"/>
</entity>
<!--  StateMachineInstanceStateEvent  -->
<entity name="StateMachineInstanceStateEvent" root="true" scope="internal">
<description> A StateMachineInstanceStateEvent represents an event of a finite state machine instance. </description>
<property name="id" type="string" key="true" code="-80300"> The unique instance identifier. </property>
<property name="stateId" type="string" required="true" readonly="true" code="-80301"> The instance identifier of the state to which the event belongs. </property>
<property name="checkpoint" type="string" required="true" readonly="true" code="-80302"> The checkpoint name of the event. </property>
<property name="index" type="long" required="true" readonly="true" code="-80303"> The index of the event within the state in order of creation. </property>
<property name="retryIndex" type="long" required="true" readonly="true" code="-80304"> The index of the retrying of the state in order of execution. </property>
<property name="data" type="object" required="true" readonly="true" code="-80305"> The data of the event. </property>
<property name="status" type="string" required="true" readonly="true" code="-80305"> The status of the event. </property>
<index name="i1" properties="stateId checkpoint index retryIndex" unique="tenant"/>
<index name="i2" properties="stateId checkpoint retryIndex"/>
<!--  required by StateMachineInstance delete operations  -->
<index name="i3" properties="stateId"/>
</entity>
<!--  Trigger  -->
<entity name="Trigger" scope="internal">
<description> A Trigger represents an event that will prompt the execution of the associated StateMachine. </description>
<property name="id" type="string" key="true" code="-80400"> The unique instance identifier. </property>
<property name="type" type="string" required="true" readonly="true" values="scheduled notification" code="-80401"> The type of trigger. </property>
<property name="data" type="any" readonly="true" code="-80402"> The state machine input data (scheduled Trigger) or additional data to be combined with subscription data and processed into state machine input using the JSON path expression in "path" (notification Trigger). </property>
<property name="path" type="string" readonly="true" code="-80403"> The JSON path expression that will be used to process the subscription data into state machine input data. The default value is "$", which means all the subscription data will be passed as input (notification Trigger only). You can recover the "data" field value by using "$.additionalData" as the "path" value. </property>
<property name="notification" type="object" readonly="true" code="-80404"> The notification information that will be used to determine which notification will trigger the StateMachine (required for notification Trigger). Notification data must contain an "entity" field, specifying the type of entity that was modified, and an "operation" field, specifying the type of operation performed on the instance. Notification data may also contain an "identifier" field, specifying the instance that was modified. </property>
<property name="schedule" type="object" readonly="true" code="-80405"> The cron schedule information that will be used to determine when the StateMachine should run (required for scheduled Trigger). Schedule data must contain a "value" field, which determines the cron value of the schedule, and a "startDate" field, which determines the start datetime of the execution schedule range. Schedule data may contain a "recurrent" field, which determines whether the state machine execution will repeat, and an "endDate" field, which determines the end datetime of the execution schedule range. Schedule data may also contain a "timeZone" field (in IANA format), which determines the time zone the schedule will use to execute the state machine. </property>
</entity>
</entities>`