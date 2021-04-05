  # CBInterface
  * [Home](./Home)
  * [Configuration & Setup](./Configuration)
    * [API Access](./Configuration#api-access)
       * [PSC API Permissions](./Configuration#psc-api-permissions)
       * [PSC Live Response](./Configuration#psc-adding-live-response-credentials)
    * [Multiple CB Environments?](./Configuration#carbon-black-environment-selection)
    * [Time Zone](./Configuration#your-timezone)
  * [Functionality](./Functionality)
    * CB Product Independent
      * [Process Querying](./ProcessQuerying)
      * [Process Investigation](./ProcessInvestigation) 
      * [Live Response](./LiveResponse)
        * [Commands](./LiveResponse#live-respoonse-commands)
        * [Collection](./LiveResponse#live-response-collection)
        * [Remediation](./LiveResponse#live-response-remediation)
        * [Playbooks](./LiveResponse#live-response-playbooks)
        * [Scripted Live Response](./LiveResponse#live-response-remediation-scripts)
        * [Quarantine/Isolation/Containment](./LiveResponse#endpoint-containment)
        * [General/Other](./LiveResponse#general-live-response-commands)
          * [Put files](./LiveResponse#put-file)
          * [Execute commands](./LiveResponse#execute)
      * Enumerations
      * Sessions
    * CBC PSC Only
      * [Device Queries](./DeviceQueries)
      * [Intel](./Intel)
        * [Watchlists](./EDR-Watchlists)
        * [Feeds](./Feeds)
        * [Alerts](./Alerts)
        * [Migrations](./Migrations)
      * [Universal Binary Store](./UBS)
    * CB Response Only
      * [Sensor Queries](./SensorQueries)
      * [Watchlists](./ResponseWatchlists)
  * [Examples & Guides](./Examples)
    * Process Queries
    * [Process Event Carving](./Architectural-Overview)
    * Live Response
      * [Collecting Browsing History](./ExLRCollect#browsing-history)
      * [Remediation Script](./ExScriptedRemediation)
      * [Collect File](./EngineFactoryObjectInterface)
      * [Deleting File](./EngineObjectInterface)
      * [Containing Device](./PersistorFactoryObjectInterface)
  * Guides
    * [Creating Playbooks](./Guide-Playbooks)