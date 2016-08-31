To use this library with SAML2, just add the following element to the _SAML20Federation_ section of the Web.config:


    <saml2>
        ...
        <logging loggingFactory="SAML2.Logging.CommonLogging.CommonLoggingLoggerFactory, SAML2.Logging.CommonLogging" />
    </saml2>

