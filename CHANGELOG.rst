Change log for dserver-notification-plugin
==========================================

This project uses `semantic versioning <http://semver.org/>`_.
Starting with 0.5.0, this change log follows
`keep a changelog <http://keepachangelog.com/>`_.

[0.5.0] - 2026-11-30
--------------------

Changed
^^^^^^^

- **Breaking:** ``DSERVER_NOTIFY_ALLOW_ACCESS_FROM`` now defaults to
  ``127.0.0.1/32`` (loopback only) instead of ``0.0.0.0/0`` (any IP). The
  webhook ``POST /webhook/notify`` performs no authentication, so deployments
  must set this to the network their storage backend sends notifications
  from. A warning is logged if it is set to ``0.0.0.0/0``
- **Breaking:** requires Python 3.10 or later
- Build system changed from ``setuptools`` to ``flit`` with ``flit_scm``;
  the version is still derived from git tags
- Project moved to the ``jic-dtool`` GitHub organization; URLs updated

Fixed
^^^^^

- Malformed notifications (no content type, missing or empty ``Records``,
  missing ``eventName`` or ``s3``) are rejected with ``400 Bad Request``
  instead of failing with ``500 Internal Server Error``
- Typo in the ``dservercore.extension`` entry point name
  (``NotficationExtension`` is now ``NotificationExtension``)

0.4.3 (20Nov24)
---------------

* Detailed logging, more header fields treated.

0.4.2 (20Nov24)
---------------

* Return proper error code on request without content.
* Filter IPs by ``HTTP_X_REAL_IP`` if header entry is present. This is usually the case when header is rewritten by reverse proxy.

0.4.1 (9Jul24)
---------------

* Automated github release creation

0.4.0 (13Jun24)
---------------

* Exchanged ``dtool-lookup-server`` dependency for ``dservercore``

0.3.0 (07Jun24)
---------------

* Rebranded prefix ``dtool-lookup-server-`` to ``dserver-``
* Switched from ``setup.py`` to ``pyproject.toml``
* Adapted to new dserver REST API standard.

0.2.2 (09Mar22)
---------------

* Robust registration of datasets by

0.2.1 (09Mar22)
---------------

* webhook/notify route correctly processes NetApp StorageGRID SNS endpoint S3
  event notifications

0.2.0 (25Feb22)
---------------

* dserver config/info route yields this plugin's config as well
* Introduced webhook/notify route

0.1.1 (23May21)
---------------

* Update for Flask-JWT-Notification >=4.0

0.1.0 (23May21)
---------------

* Listen to elastic-search notifications
* Register and delete datasets based on notification
* IP filtering for security
