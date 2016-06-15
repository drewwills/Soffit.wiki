## Proposal [WiP] -- Create the following POJOs for JSON serialization and POST to the serviceUrl

* Bundle
    * Request
        * Etag (String)
        * Attributes (Map\<String,Object>)
        * AuthType (String)
        * PreferredLocale
        * SupportedLocales
        * Parameters (Map\<String,List\<String>>)
        * PortalInfo (String)
        * SupportedPortletModes
        * SupportedWindowStates
        * PortletMode (String)
        * Preferences (Map\<String,List\<String>>)
        * Properties (Map\<String,List\<String>>)
        * Scheme (String)
        * ServerName (String)
        * ServerPort (int)
        * WindowId (String)
        * WindowState (String)
        * Secure (boolean)        
    * Response
        * Namespace (String)
        * PreferredContentType (String)
        * SupportedContentTypes List\<String>
    * User
        * Username
        * Attributes (Map\<String,List\<String>>)
        * Roles (List\<Role>)
            * Id (String)
            * Name (String)
        * Session
            * CreationTime (long)
            * MaxInactiveInterval
            * Attributes (Map\<String,Object>)
    * Context
        * Attributes (Map\<String,Object>)
        * ContainerRuntimeOptions (List\<String>)
        * getInitParameters (List\<String>)
        * ServerInfo (String)
    * Definition
        * Title (String)
        * Name (String)
        * FName (String)
        * Description (String)
        * Timeout (int)
        * Categories (List\<String>)
        * Parameters (Map\<String,String>)

