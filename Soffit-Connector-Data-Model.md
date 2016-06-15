## Proposal [WiP] -- Create the following POJOs for JSON serialization and POST to the serviceUrl

* Bundle
    * Request
        * Etag (String)
        * Attributes (Map<String,Object>)
        * AuthType (String)
        * PreferredLocale
        * SupportedLocales
        * Parameters (Map<String,List<String>>)
        * PortalInfo (String)
        * SupportedPortletModes
        * SupportedWindowStates
        * PortletMode
        * Preferences (Map<String,List<String>>)
        * Properties (Map<String,List<String>>)
        * Scheme (String)
        * ServerName (String)
        * ServerPort (int)
        * WindowId (String)
        * WindowState
        * Secure (boolean)        
    * Response
        * Namespace
        * PreferredContentType
        * SupportedContentTypes
    * User
        * Username
        * Attributes (Map<String,List<String>>)
        * Roles (List<Role>)
            * Id
            * Name
        * Session
            * CreationTime
            * MaxInactiveInterval
            * Attributes (Map<String,Object>)
    * Context
        * Attributes (Map<String,Object>)
        * ContainerRuntimeOptions (List<String>)
        * getInitParameters (List<String>)
        * ServerInfo (String)

