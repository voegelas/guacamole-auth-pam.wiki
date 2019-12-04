Add the option no_ccache to /etc/pam.d/guacamole if you use pam_krb5.

    # The PAM configuration file for Guacamole logins
    
    auth    requisite       pam_krb5.so minimum_uid=1000 no_ccache
    account requisite       pam_krb5.so minimum_uid=1000