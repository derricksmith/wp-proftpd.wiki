```
Port 0
<Global>
    DenyFilter \*.*/,"%"
    ListOptions "-l"
    DefaultRoot ~
    RequireValidShell off 
    MultilineRFC2228 on
    ShowSymlinks on

    TimeoutNoTransfer 600
    TimeoutStalled 600
    TimeoutIdle 1200
 
    Umask 022 022
    AllowOverwrite on

    MaxClients 30
    DeferWelcome on
    CreateHome on dirmode 755

    PassivePorts 60000 65535
	
	<IfModule mod_sql.c>
	    SQLBackend                      mysql
	    SQLAuthTypes                    bcrypt
	    SQLPasswordEngine               on
 	    SQLPasswordEncoding             base64
	    SQLPasswordRounds               8
	    SQLEngine                       on
	    AuthOrder			    mod_sql.c
	    SQLConnectInfo	            {database name}@{hostname} {database user} "{database password}"	
	    SQLAuthenticate		    users
	    SQLGroupInfo		    wp_proftpd_groups groupname gid members
	    SQLUserInfo                     custom:/get-user-by-name
	    SQLMinID                        500

	    SQLLog                          PASS updatecount
	    SQLNamedQuery                   updatecount FREEFORM "CALL wp_proftpd_update_count('%U')"

	    SQLLog                          PASS,DELE,MKD,RETR,RMD,RNFR,RNTO,STOR,APPE extendedlog
	    SQLNamedQuery                   extendedlog FREEFORM "CALL wp_proftpd_insert_log('%a', '%U', '%r')"
	</IfModule>
</Global>
# =============================================================================
# FTPS (TLS Secure)
# =============================================================================
<IfModule mod_tls.c>
<VirtualHost 0.0.0.0>
    ServerName "FTPS (implicit TLS)"
    Port 2121
    TransferLog /var/log/proftpd/ftps.log
    
    SQLNamedQuery get-display-login FREEFORM "CALL wp_proftpd_get_variable('ftps_display_login')"
    DisplayLogin sql:/get-display-login

    TLSEngine                  on
    TLSRequired                on
    TLSRSACertificateFile      /etc/proftpd/ssl/zippy.cert
    TLSRSACertificateKeyFile   /etc/proftpd/ssl/zippy.key

    <Limit LOGIN>
        AllowAll
    </Limit>
	
    SQLNamedQuery get-user-by-name FREEFORM "CALL wp_proftpd_get_ftp_user_by_username('%U','ftps')"
	
</VirtualHost>
</IfModule>

# =============================================================================
# SFTP (SSH Secure)
# =============================================================================
<IfModule mod_sftp.c>
<VirtualHost 0.0.0.0>
    ServerName "FTP"
    Port 2222
	
    SFTPEngine on
    SFTPLog /var/log/proftpd/sftp.log
    
    SQLNamedQuery get-display-login FREEFORM "CALL wp_proftpd_get_variable('sftp_display_login')"
    SFTPDisplayBanner sql:/get-display-login
    
    SFTPDigests hmac-sha2-256 hmac-sha2-512
   

    # Configure the RSA and ECDSA host keys, using the same host key
    # files that OpenSSH uses.
    #SFTPHostKey /etc/proftpd/ssh/ssh_host_rsa_key
    #SFTPHostKey /etc/proftpd/ssh/ssh_host_ecdsa_key
    SQLNamedQuery get-user-authorized-keys FREEFORM "CALL wp_proftpd_get_ftp_user_authorized_keys('%U')"    
    #SFTPAuthorizedUserKeys custom:/get-user-authorized-keys
    
    # Enable compression
    SFTPCompression delayed

    # More then FTP max logins, as there are more ways to authenticate
    # using SSH2.
    MaxLoginAttempts 6
	
    SQLNamedQuery get-user-by-name FREEFORM "CALL wp_proftpd_get_ftp_user_by_username('%U','sftp')"
</VirtualHost>
</IfModule>

# =============================================================================
# Unsecured FTP 
# =============================================================================
<VirtualHost 0.0.0.0>
    ServerName "FTP"
    Port 21
	
    SQLNamedQuery get-display-login FREEFORM "CALL wp_proftpd_get_variable('ftp_display_login')"
    #DisplayLogin sql:/get-display-login
    DisplayConnect sql:/get-display-login

    <Limit LOGIN>
        AllowAll
    </Limit>
	
    SQLNamedQuery get-user-by-name FREEFORM "CALL wp_proftpd_get_ftp_user_by_username('%U','ftp')"
</VirtualHost>
```