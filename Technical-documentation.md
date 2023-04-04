



# System modules
## Input-smtp

## Input-ws

## Mail-sender

## Mail-tracker

## Mime-proc

## UI plugins

# Track pixel server

# Application properties description
This section contain description of properties, which can be modified in application.properties configuration file. Properties are grouped into categories and contains property name, description, default value as well as example of value (or valid values in some cases).

## SMTP servers
### SMTP receiver - explicit
**Property name:** app.mail.explicitTls.smtpReceiver.auth
>**Description:** If set to true, athentication is required for this SMTP server.
>**Default value:** true
>**Example:** true, false

**Property name:** app.mail.explicitTls.smtpReceiver.enabled
>**Description:** If set to true, this SMTP server will be enabled for doMail processing.
>**Default value:** true
>**Example:** true, false

**Property name:** app.mail.explicitTls.smtpReceiver.enableTls
>**Description:** If set to true, TLS is enabled for this SMTP server.
>**Default value:** true
>**Example:** true, false

**Property name:** app.mail.explicitTls.smtpReceiver.password
>**Description:** Password for authentication to this SMTP server.
>**Default value:** 
>**Example:** 

**Property name:** app.mail.explicitTls.smtpReceiver.port
>**Description:** Port used for this SMTP server.
>**Default value:** 587
>**Example:** 

**Property name:** app.mail.explicitTls.smtpReceiver.requireTls
>**Description:** If set to true, TLS is required for this SMTP server.
>**Default value:** true
>**Example:** true, false

**Property name:** app.mail.explicitTls.smtpReceiver.user
>**Description:** Username for authentication to this SMTP server.
>**Default value:** 
>**Example:** 

### SMTP receiver - implicit
**Property name:** app.mail.implicitTls.smtpReceiver.auth
>**Description:** If set to true, athentication is required for this SMTP server.
>**Default value:** true
>**Example:** true, false

**Property name:** app.mail.implicitTls.smtpReceiver.enabled
>**Description:** If set to true, this SMTP server will be enabled for doMail processing.
>**Default value:** true
>**Example:** true, false

**Property name:** app.mail.implicitTls.smtpReceiver.enableTls
>**Description:** If set to true, TLS is enabled for this SMTP server.
>**Default value:** true
>**Example:** true, false

**Property name:** app.mail.implicitTls.smtpReceiver.password
>**Description:** Password for authentication to this SMTP server.
>**Default value:** 
>**Example:** 

**Property name:** app.mail.implicitTls.smtpReceiver.port
>**Description:** Port used for this SMTP server.
>**Default value:** 465
>**Example:** 

**Property name:** app.mail.implicitTls.smtpReceiver.requireTls
>**Description:** If set to true, TLS is required for this SMTP server.
>**Default value:** false
>**Example:** true, false

**Property name:** app.mail.implicitTls.smtpReceiver.user
>**Description:** Username for authentication to this SMTP server.
>**Default value:** 
>**Example:** 

### SMTP receiver - plain
**Property name:** app.mail.plain.smtpReceiver.auth
>**Description:** If set to true, athentication is required for this SMTP server.
>**Default value:** false
>**Example:** true, false

**Property name:** app.mail.plain.smtpReceiver.enabled
>**Description:** If set to true, this SMTP server will be enabled for doMail processing.
>**Default value:** true
>**Example:** true, false

**Property name:** app.mail.plain.smtpReceiver.enableTls
>**Description:** If set to true, TLS is enabled for this SMTP server.
>**Default value:** false
>**Example:** true, false

**Property name:** app.mail.plain.smtpReceiver.password
>**Description:** Password for authentication to this SMTP server.
>**Default value:** 
>**Example:** 

**Property name:** app.mail.plain.smtpReceiver.port
>**Description:** Port used for this SMTP server.
>**Default value:** 25
>**Example:** 

**Property name:** app.mail.plain.smtpReceiver.requireTls
>**Description:** If set to true, TLS is required for this SMTP server.
>**Default value:** false
>**Example:** true, false

**Property name:** app.mail.plain.smtpReceiver.user
>**Description:** Username for authentication to this SMTP server.
>**Default value:** 
>**Example:** 

### SMTP sender(s)
**Property name:** app.mail[.id].smtp.port
>**Description:** Port used for this SMTP server.
>**Default value:** 
>**Example:** 587

**Property name:** app.mail[.id].smtp.user
>**Description:** Username for authentication to this SMTP server.
>**Default value:** 
>**Example:** testdm@dominanz.eu

**Property name:** app.mail[.id].smtp.auth
>**Description:** If set to true, athentication is required for this SMTP server.
>**Default value:** true
>**Example:** true,false

**Property name:** app.mail[.id].smtp.tls
>**Description:** If set to true, TLS is required for this SMTP server.
>**Default value:** true
>**Example:** true,false

**Property name:** app.mail[.id].smtp.host
>**Description:** Host address of SMTP server.
>**Default value:** 
>**Example:** mail.hostmaster.sk

**Property name:** app.mail[.id].smtp.password
>**Description:** Password for authentication to this SMTP server.
>**Default value:** 
>**Example:** 

### Global SMTP settings
**Property name:** app.mail.cacheSmtpConnectTimeMs
>**Description:** Time in miliseconds for how long doMail keeps connetion to SMTP servers.
>**Default value:** 60000
>**Example:** 

**Property name:** app.mail.fromAddress
>**Description:** Default sender address used in sent emails.
>**Default value:** 
>**Example:** testdm@dominanz.eu

**Property name:** app.mail.fromName
>**Description:** Default sender name used in sent emails.
>**Default value:** 
>**Example:** doMail-test - TestVM

## Return-path
### IMAP server(s)
**Property name:** app.mail[.id].returnPath
>**Description:** Email address, where notification for undelivered email is sent (return-path for email).
>**Default value:** 
>**Example:** testdm@dominanz.eu

**Property name:** app.mail[.id].returnPath.serverUrl
>**Description:** URL address of IMAP server, where notification for undelivered email is sent.
>**Default value:** 
>**Example:** mail.hostmaster.sk

**Property name:** app.mail[.id].returnPath.login
>**Description:** Username for authentication to return-path server.
>**Default value:** 
>**Example:** testdm@dominanz.eu

**Property name:** app.mail[.id].returnPath.password
>**Description:** Password for authentication to return-path server.
>**Default value:** 
>**Example:** 

**Property name:** app.mail[.id].returnPath.pollInterval
>**Description:** Polling interval in minutes for downloading data from return-path server.
>**Default value:** 
>**Example:** 10000

**Property name:** app.mail[.id].returnPath.maxMessagesPerPoll
>**Description:** Maximum number of emails downloaded per access to return-path server.
>**Default value:** 
>**Example:** 5

### Custom search
**Property name:** app.imap.search.customize
>**Description:** If set to true, custom search for imap server (returned emails).
>**Default value:** false
>**Example:** true, false

**Property name:** app.imap.search.deleteWhenProcessed
>**Description:** If set to true, returned email will deleted after processing by doMail.
>**Default value:** false
>**Example:** true, false

**Property name:** app.imap.search.notDeleted
>**Description:** If set to true, search for returned emails will be limited to undeleted emails.
>**Default value:** true
>**Example:** true, false

**Property name:** app.imap.search.notSeen
>**Description:** If set to true, search for returned emails will be limited to not unread emails.
>**Default value:** true
>**Example:** true, false

**Property name:** app.imap.search.recent
>**Description:** If set to true, search for returned emails will be limited to recent emails.
>**Default value:** true
>**Example:** true, false

**Property name:** app.imap.search.useFlag
>**Description:** If set to true, search for returned emails will be limited to emails with user flag.
>**Default value:** true
>**Example:** true, false

**Property name:** app.imap.search.userFlag
>**Description:** Name of the user flag used with app.imap.search.useFlag setting.
>**Default value:** domic-mail-track-read
>**Example:** domic-mail-track-read

## Performance
### Performance monitoring
**Property name:** app.inputws.measurePerformance
>**Description:** If set to true, information about performance will be wrriten to log file for module input-ws.
>**Default value:** true
>**Example:** true, false

**Property name:** app.inputws.measurePerformance.frequency
>**Description:** Frequency of performance logging, number specifies amount of processed emails in module input-ws.
>**Default value:** 100
>**Example:** 

**Property name:** app.mail.measurePerformance
>**Description:** If set to true, information about performance will be wrriten to log file for module mail-send.
>**Default value:** true
>**Example:** true, false

**Property name:** app.mail.measurePerformance.frequency
>**Description:** Frequency of performance logging, number specifies amount of processed emails in module mail-send.
>**Default value:** 100
>**Example:** 

**Property name:** app.proc.measurePerformance
>**Description:** If set to true, information about performance will be wrriten to log file for module mime-proc.
>**Default value:** true
>**Example:** true, false

**Property name:** app.proc.measurePerformance.frequency
>**Description:** Frequency of performance logging, number specifies amount of processed emails in module mime-proc.
>**Default value:** 100
>**Example:** 

### CPU threads count
**Property name:** app.mailSend.threads.normal
>**Description:** Number of CPU threads used for processing of requests with normal priority in module mail-send.
>**Default value:** 
>**Example:** 2-4

**Property name:** app.mailSend.threads.priority
>**Description:** Number of CPU threads used for processing of requests with high priority in module mail-send.
>**Default value:** 
>**Example:** 1-1

**Property name:** app.proc.threads.normal
>**Description:** Number of CPU threads used for processing of requests with normal priority in module mime-proc.
>**Default value:** 
>**Example:** 2-4

**Property name:** app.proc.threads.priority
>**Description:** Number of CPU threads used for processing of requests with high priority in module mime-proc.
>**Default value:** 
>**Example:** 1-1

## Security
### Certificates
**Property name:** app.sign.alias
>**Description:** Alias for default certifikate used for signing of PDF attachments.
>**Default value:** le-2fddeeeb-0034-4d92-ace8-045e578753b2
>**Example:** 

**Property name:** app.sign.keystore.file
>**Description:** Path to keystore file.
>**Default value:** /opt/dominanz/domail/data/certificates/domicProd.PDF.keystore
>**Example:** 

**Property name:** app.sign.keystore.password
>**Description:** Password for keystore.
>**Default value:** 
>**Example:** 

**Property name:** app.sign.[.id].alias
>**Description:** Identificator of certificate stored in keystore (this Id is also used as part of property name).
>**Default value:** le-2fddeeeb-0034-4d92-ace8-045e578753b2
>**Example:** 

**Property name:** app.sign.[.id].alias.password
>**Description:** Password for certificate with identificator "id".
>**Default value:** DomicTest123
>**Example:** 

**Property name:** app.sign.location
>**Description:** Location of PDF signature.
>**Default value:** Bratislava
>**Example:** 

**Property name:** app.sign.reason
>**Description:** Reason of PDF signature.
>**Default value:** Signing
>**Example:** 

**Property name:** app.sign.visibleSignature
>**Description:** If set to true, signature will be visible in PDF document.
>**Default value:** 
>**Example:** true, false

**Property name:** app.signEmail.algorithm
>**Description:** Algirithm used for PDF signature.
>**Default value:** SHA1withRSA
>**Example:** SHA1withRSA

**Property name:** app.signEmail.sign
>**Description:** If set to true, PDF attachments will be signed with certificate (certificate with id defined in app.sign.alias will be used)
>**Default value:** false
>**Example:** true, false

**Property name:** keystore.file.name
>**Description:** 
>**Default value:** 
>**Example:** domail.keystore

**Property name:** keystore.password
>**Description:** 
>**Default value:** 
>**Example:** 

### DKIM
**Property name:** app.dkim.use
>**Description:** If set to true, DKIM verification will be used before email is sent.
>**Default value:** false
>**Example:** true, false

**Property name:** app.dkim.immediateValidation
>**Description:** If set to true, DKIM verification will run sooner, during email generaion.
>**Default value:** false
>**Example:** true, false

## Filter
### Blacklist
**Property name:** app.blacklist.reason.codes
>**Description:** List of SMTP delivery error codes (separated by comma), which will increase blacklist treshold counter. If this counter exceeds defined treshold, recipient address will be added to blacklist automatically. If no codes are specified, all error codes will cause increse of treshold counter.
>**Default value:** 511,512,521,522
>**Example:** 511,512,521,522

**Property name:** app.blacklist.threshold
>**Description:** If this treshold is exceeded due to failed email delivery, recipient address will be added to blacklist (see app.blacklist.reason.codes setting)
>**Default value:** 10
>**Example:** 

### Whitelist
**Property name:** app.whitelist.global.active
>**Description:** If set to true, whitelist will be enabled.
>**Default value:** false
>**Example:** true,false

**Property name:** app.whitelist.reason.codes
>**Description:** List of SMTP delivery error codes (separated by comma), which will NOT increase blacklist treshold counter (see app.blacklist.reason.codes)
>**Default value:** 447
>**Example:** 447,511

### Firewall
**Property name:** app.mail.firewall.prefix
>**Description:** Prefix for email address of recipient (address starts with), which is allowed through firewall (Primarily intended for testing.)
>**Default value:** 
>**Example:** no-reply@

**Property name:** app.mail.firewall.suffix
>**Description:** Suffix for email address of recipient (address ends with), which is allowed through firewall (Primarily intended for testing.)
>**Default value:** 
>**Example:** dominanaz.sk

## Miscellaneous
### Paths
**Property name:** app.fs.emlPath
>**Description:** Path to directory, where emails (.eml files), which were generated by doMail, will be stored.
>**Default value:** /opt/dominanz/comic/comic_srv/domic-fs/eml/
>**Example:** /opt/dominanz/comic/comic_srv/domic-fs/eml/

**Property name:** app.fs.originalReqPath
>**Description:** Path to directory, where incoming requests will be stored in their unmodified form (.eml files from SMTP channel, .xml a .json files from REST/SOAP channel), 
>**Default value:** /opt/dominanz/domail/domail-fs/origReq/
>**Example:** /opt/dominanz/domail/domail-fs/origReq/

**Property name:** app.fs.storagePath
>**Description:** Path to directory, where incoming requests will be stored after initial processing.
>**Default value:** /opt/dominanz/domail/domail-fs/req/
>**Example:** /opt/dominanz/domail/domail-fs/req/

**Property name:** app.fs.templatePath
>**Description:** Path to directory, where templates for generating emails are stored.
>**Default value:** /opt/dominanz/domail/domail-fs/templates/
>**Example:** /opt/dominanz/domail/domail-fs/templates/

**Property name:** app.fs.thumbnailPath
>**Description:** Path to directory, where pictures and thumbnails from gallery will be stored.
>**Default value:** /opt/dominanz/domail/domail-fs/thumbnails/
>**Example:** /opt/dominanz/domail/domail-fs/thumbnails/

**Property name:** app.fs.keystorePath
>**Description:** Path to directory, where certificates will be stored (certificates used for singing pdf, DKIM certificates, etc.).
>**Default value:** /opt/dominanz/domail/domail-fs/keystores/
>**Example:** /opt/dominanz/domail/domail-fs/keystores/

**Property name:** app.mail.attachments.directory
>**Description:** Path to directory, where common attachments will be stored.
>**Default value:** /opt/dominanz/domail/domail-fs/templates/
>**Example:** /opt/dominanz/domail/domail-fs/templates/

### Track pixel
**Property name:** app.track.pixel.DESede.key
>**Description:** Encryption key for track pixel control field.
>**Default value:** Hallowed_are_the_Ori
>**Example:** 

**Property name:** app.track.pixel.entries.url
>**Description:** URL address of the web service for reading track pixel records.
>**Default value:** http://localhost:50080/entriesAfter?passphrase=Hallowed_are_the_Ori&id=
>**Example:** 

**Property name:** app.trackPixel.url
>**Description:** URL address of the track pixel server.
>**Default value:** http://localhost:50080/trackPixel?id=
>**Example:** 

**Property name:** app.trackPixelReader.delayMs
>**Description:** Time in miliseconds between two consecutie readings of track pixel records.
>**Default value:** 60000
>**Example:** 

### Test mode
**Property name:** app.mail.testMode.clearRecipients
>**Description:** If set to true and doMail is in test mode, original recipients will be removed from communication.
>**Default value:** true
>**Example:** true, false

**Property name:** app.mail.testMode.recipient
>**Description:** If set to true and doMail is in test mode, this recipient will be added to communication.
>**Default value:** 
>**Example:** tester@dominanz.sk

**Property name:** app.mail.testMode.send
>**Description:** If set to true and doMail is in test mode, email will be sent to specified recipients, otherwise email will not be sent.
>**Default value:** false
>**Example:** true, false

### QR plugin
**Property name:** qr.code.margin
>**Description:** Margin of QR code (in pixels) used by QR plugin in PDF files.
>**Default value:** 0
>**Example:** 

**Property name:** qr.code.size
>**Description:** Size of QR code (in pixels) used by QR plugin in PDF files.
>**Default value:** 200
>**Example:** 

### Apache tomcat
**Property name:** server.port
>**Description:** Port used by Apache Tomcat server.
>**Default value:** 9093
>**Example:** 9093

**Property name:** tomcat.ajp.enabled
>**Description:** If set to true, AJP protokol will be used on Tomcat server.
>**Default value:** true
>**Example:** true, false

**Property name:** tomcat.ajp.port
>**Description:** 
>**Default value:** 9094
>**Example:** 9094

## Active MQ
### Queue names
**Property name:** app.mq.input.normal
>**Description:** Name of queue for processing of requests with normal priority in ActiveMQ.
>**Default value:** COM_IN_normal
>**Example:** 

**Property name:** app.mq.input.priority
>**Description:** Name of queue for processing of requests with high priority in ActiveMQ.
>**Default value:** COM_IN_priority
>**Example:** 

**Property name:** app.mq.mail.normal
>**Description:** Name of queue for sending emails with normal priority in ActiveMQ.
>**Default value:** COM_MAIL_normal
>**Example:** 

**Property name:** app.mq.mail.priority
>**Description:** Name of queue for sending emails with high priority in ActiveMQ
>**Default value:** COM_MAIL_priority
>**Example:** 

### Notifications
**Property name:** app.notifications.active
>**Description:** If set to true, notifications about change of email status will be sent do ActiveMQ.
>**Default value:** true
>**Example:** true, false

**Property name:** app.notifications.log
>**Description:** If set to true, notifications about change of email status will be sent do log file.
>**Default value:** true
>**Example:** true, false

### Failure delays
**Property name:** system.failure.mq.minDelay
>**Description:** 
>**Default value:** 60000
>**Example:** 

**Property name:** system.failure.mq.maxDelay
>**Description:** 
>**Default value:** 900000
>**Example:** 

### JMX protocol
**Property name:** app.jmx.mq.url
>**Description:** 
>**Default value:** 
>**Example:** service:jmx:rmi:///jndi/rmi://localhost:51100/jmxrmi

**Property name:** app.jmx.mq.queue.prefix
>**Description:** 
>**Default value:** 
>**Example:** org.apache.activemq:type=Broker,brokerName=DOMAIL_BROKER,destinationType=Queue,destinationName=

**Property name:** app.jmx.mq.user
>**Description:** 
>**Default value:** 
>**Example:** 

**Property name:** app.jmx.mq.password
>**Description:** 
>**Default value:** 
>**Example:** 

## Spring configuration
### Active MQ
**Property name:** spring.activemq.broker-url
>**Description:** URL address of ActiveMQ server.
>**Default value:** tcp://localhost:61616
>**Example:** 

**Property name:** spring.activemq.packages.trust-all
>**Description:** 
>**Default value:** true
>**Example:** true, false

**Property name:** spring.activemq.packages.trusted
>**Description:** 
>**Default value:** sk.dominanz.comic.common.data
>**Example:** sk.dominanz.comic.common.data

**Property name:** spring.activemq.user
>**Description:** Password for authentication to ActiveMQ server.
>**Default value:** admin
>**Example:** 

**Property name:** spring.activemq.password
>**Description:** Username for authentication to ActiveMQ server.
>**Default value:** admin
>**Example:** 

### Data source
**Property name:** spring.datasource.url
>**Description:** Connection string (URL address) to database.
>**Default value:** jdbc:postgresql://localhost:5432/domail
>**Example:** jdbc:postgresql://localhost:5432/domail

**Property name:** spring.datasource.driverClassName
>**Description:** Java class used to connect to the database.
>**Default value:** org.postgresql.Driver
>**Example:** org.postgresql.Driver

**Property name:** spring.datasource.username
>**Description:** Username for authentication to database server.
>**Default value:** domail
>**Example:** 

**Property name:** spring.datasource.password
>**Description:** Password for authentication to database server.
>**Default value:** domaildomail
>**Example:** 

**Property name:** spring.datasource.maximumPoolSize
>**Description:** The maximum size of the pool for datasource.
>**Default value:** 4
>**Example:** 4

**Property name:** spring.datasource.minimumIdle
>**Description:** Minimum number of idle connections.
>**Default value:** 2
>**Example:** 2

### Hibernate
**Property name:** spring.jpa.database
>**Description:** Database name
>**Default value:** POSTGRESQL
>**Example:** POSTGRESQL

**Property name:** spring.jpa.show-sql
>**Description:** If set to true, sql queries (used by hiberbate) will be logged.
>**Default value:** false
>**Example:** true, false
