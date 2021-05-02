# Welcome to the opencart-shurjopay-3.x.x wiki!
Please check your browser.

# Auto Session timeout problem solved here

* system/framework.php
code: setcookie($config->get('session_name'), $session->getId(), ini_get('session.cookie_lifetime'), ini_get('session.cookie_path').'; SameSite=None', ini_get('session.cookie_domain'),true,true);

* catalog/controller/startup/session.php

Code: setcookie($this->config->get('session_name'), $this->session->getId(), ini_get('session.cookie_lifetime'), ini_get('session.cookie_path').'SameSite=None', ini_get('session.cookie_domain'),true,true);



I removed the template cache, SASS. [ok]
clear and refresh in modifications [ok]
clear cache addon chrome [ok]
and private mode [ok]