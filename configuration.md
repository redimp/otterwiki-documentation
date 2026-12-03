# Configuration

The [[Installation Guide|Installation]] can be found [[here|Installation]].

An Otter Wiki is configured in the application via the <i class="fas fa-cogs"></i>
 **Settings** interface as admin user. Alternatively you configure the variables via the
`settings.cfg` or via environment variables.

*Please note:* What is set in the config file `settings.cfg` will be overwritten first
by the environment variables if they are set and second by the settings configured
via the settings interface, which are stored in the database. In brief: `Settings Interface > Environment Variables > settings.cfg`.

### Application Preferences

| Variable           | Default | Example        | Description                                  |
|--------------------|---------|----------------|----------------------------------------------|
| `SITE_NAME`        | `'An Otter Wiki'` | `'Otterwiki'`   | The `SITE_NAME` displayed on every page and email |
| `SERVER_NAME`      | `''` | `'wiki.domain.tld'` | Set this to the domain running the wiki. In general it's advisable to be set, behind a well configured reverse proxy this is optional. Used for generating external URLs. |
| `SITE_LOGO`        | `''` | `'/Home/a/logo.png'` | Customize navbar logo url (can be a page attachment) |
| `SITE_DESCRIPTION` | `''` | <code>'A minimalistic wiki powered by<br/> python, markdown and git.'</code> | The default description used in `<meta>` tags |
| `SITE_ICON`        | `''` | `'/Home/a/favicon-32x32.png'` | Configure via an url to the image that is displayed as favicon (tab icon, URL icon, bookmark icon). This can be an attachment |
| `SITE_LANG`        | `'en'` | `'de'` | Configures the lang attribute of the `<html>` lang used in the wiki |
| `ROBOTS_TXT`       | `'allow'` | `'disallow'` | Configures how the wiki indicates to visiting robots whether they are allowed to crawl the content, could be `allow` or `disallow` |
| `HOME_PAGE`         | `''` | `'My/Page'` | Configures which page is displayed when visiting the root URL (`/`), leave empty for default (`Home`) or define any page path, including special pages that start with `/-/` |
| `HIDE_LOGO`         | `False` | `True` | Hides or shows An Otter Wiki logo in the sidebar |


### Permission configuration

| Variable         | Default         | Description                                  |
|------------------|-----------------|----------------------------------------------|
| `READ_ACCESS`    | `'ANONYMOUS'`   | Read access to wiki pages and attachments, one of `'ANONYMOUS'`, `'REGISTERED'` or `'APPROVED'` |
| `WRITE_ACCESS`   | `'ANONYMOUS'`   | Write access to wiki pages, one of `'ANONYMOUS'`, `'REGISTERED'` or `'APPROVED'` |
| `ATTACHMENT_ACCESS` | `'ANONYMOUS'` | Write access to attachments, one of `'ANONYMOUS'`, `'REGISTERED'` or `'APPROVED'` |
| `DISABLE_REGISTRATION` | `False` | With `DISABLE_REGISTRATION=True` new users can not sign-up for a new account |
| `AUTO_APPROVAL`  | `True`          | With `AUTO_APPROVAL=True` users are approved on registration |
| `EMAIL_NEEDS_CONFIRMATION`  | `True`         | With `EMAIL_NEEDS_CONFIRMATION=True` users have to confirm their email address |
| `NOTIFY_ADMINS_ON_REGISTER` | `False` | Notify admins if a new user is registered |
| `NOTIFY_USER_ON_APPROVAL`   | `False` | Send a notification mail to users when their account has been approved by an admin |

There are four types of users in the Otterwiki: `ANONYMOUS` are non logged in users.
Users that registered via email and are logged in are `REGISTERED`, users approved via
the settings menu by an admin are `APPROVED`. In addition to the `APPROVED` flag the `ADMIN`
flag can be set. Users with the `ADMIN` flag can edit (and approve) other users. The first registered user is flagged as admin.


### Sidebar Preferences

| Variable                | Default    | Description    |
| ----------------------- | ---------- | -------------- |
| `SIDEBAR_MENUTREE_MODE` | `'SORTED'` | Mode of the sidebar page index, see below. |
| `SIDEBAR_MENUTREE_MAXDEPTH` | `''` | Limit the depth of the pages displayed to any number; leave empty for unlimited. |
| `SIDEBAR_MENUTREE_FOCUS` | `'SUBTREE'` | Set to `'SUBTREE'` to focus the page index on the current subtree, or `'OFF'` to always display all pages. |
| `SIDEBAR_MENUTREE_IGNORE_CASE` | `False` | Set to `True` to sort pages case-insensitively. Only takes effect when `RETAIN_PAGE_NAME_CASE` is enabled. Has no effect when `PAGE_INDEX_NATURAL_SORT` is enabled. |
| `PAGE_INDEX_NATURAL_SORT` | `False` | Set to `True` to sort pages case-insensitively with numbers in numeric order, e.g. `Page 1`, `Page 2`, `Page 10` instead of `Page 1`, `Page 10`, `Page 2`. Applies to the sidebar page index, the page index and the `{{PageIndex}}` embedding. See below. |
| `SIDEBAR_SHORTCUTS` | `'home pageindex createpage'` | Space-separated list of shortcuts shown in the sidebar. Available values: `home`, `pageindex`, `changelog`, `createpage`. Shortcuts not listed remain accessible via the `⋮` menu. |

For `SIDEBAR_MENUTREE_MODE` pick one of

- `''` (empty) page index not displayed
- `SORTED` directories and pages, sorted
- `DIRECTORIES_GROUPED` directories and pages, with directories grouped first
- `DIRECTORIES_ONLY` list directories only

With `PAGE_INDEX_NATURAL_SORT` enabled, runs of white space count as a single space and `_` is treated like `.`, so `Page 2.1`, `Page 2_2` and `Page 2.10` sort in that order. Directories are not listed first, except in the `DIRECTORIES_GROUPED` mode, which keeps them first and sorts each group naturally.

### Content and Editing Preferences

| Variable                | Default    | Description    |
| ----------------------- | ---------- | -------------- |
| `COMMIT_MESSAGE` | `'REQUIRED'` | Controls commit message behaviour: `'REQUIRED'` forces the user to enter one, `'OPTIONAL'` allows empty messages, `'DISABLED'` always uses the default commit message without prompting |
| `DEFAULT_COMMIT_MESSAGE` | `''` | Default commit message used when `COMMIT_MESSAGE` is `'DISABLED'` or left empty when `'OPTIONAL'`. Supports `strftime` [format codes](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes); additionally `%P` is replaced with the page name. |
| `RETAIN_PAGE_NAME_CASE` | `False` | Set to `True` to retain case of the page name in the filename used for storing the page |
| `TREAT_UNDERSCORE_AS_SPACE_FOR_TITLES` | `False` | Set to `True` to replace underscores (`_`) with spaces in page titles, breadcrumbs, and page index. If the first header of a page matches the filename, the header is used as it is. |
| `TREAT_HYPHEN_AS_SPACE_FOR_TITLES` | `False` | Set to `True` to replace hyphens (`-`) with spaces in page titles, breadcrumbs, and page index, e.g. `page-with-hyphens` is displayed as `Page With Hyphens`. If the first header of a page matches the filename, the header is used as it is, e.g. `# Jean-Luc` in `jean-luc.md`. |
| `WIKILINK_STYLE` | `''` | Set to `'LINKTITLE'` for `[[WikiPage\|Text to display]]` format, leave empty for `[[Text to display\|WikiPage]]` format (default) |
| `MAX_FORM_MEMORY_SIZE` | `1000000` | The maximum size of a submitted form, see the [Flask documentation](https://flask.palletsprojects.com/en/stable/config/#MAX_FORM_MEMORY_SIZE). Increase this if you have really large pages to edit and save. |

### Repository Management

For a detailed guide on **Repository Management** settings, please follow this link: [[Repository Management|Configuration/Repository Management]]

| Variable         | Default | Example    | Description    |
| ---------------- | ------- | ---------- | -------------- |
| `GIT_WEB_SERVER` | `False` | `True` | Set to to `True` to allow cloning the wiki via git+http(s) |
| `GIT_REMOTE_PUSH_ENABLED` | `False` | `True` | Set to `True` to enable automatic pushing to an SSH remote whenever the wiki changes |
| `GIT_REMOTE_PUSH_URL` | `''` | `'git@github.com:user/wiki.git'` | The SSH remote the wiki is pushed to |
| `GIT_REMOTE_PUSH_PRIVATE_KEY` | `''` | `'-----BEGIN OPENSSH ...'` | The SSH private key used when pushing. Leave empty if authorization is handled externally |
| `GIT_REMOTE_PUSH_PRIVATE_KEY_FILE` | `''` | `'/run/secrets/wiki_ssh_key'` | Path to a file containing the SSH private key used when pushing, e.g. a docker secret. Ignored if `GIT_REMOTE_PUSH_PRIVATE_KEY` is set |
| `GIT_REMOTE_PULL_ENABLED` | `False` | `True` | Set to `True` to enable pulling from an SSH remote, triggered via a webhook |
| `GIT_REMOTE_PULL_URL` | `''` | `'git@github.com:user/wiki.git'` | The SSH remote the wiki pulls from |
| `GIT_REMOTE_PULL_PRIVATE_KEY` | `''` | `'-----BEGIN OPENSSH ...'` | The SSH private key used when pulling. Leave empty if authorization is handled externally |
| `GIT_REMOTE_PULL_PRIVATE_KEY_FILE` | `''` | `'/run/secrets/wiki_ssh_key'` | Path to a file containing the SSH private key used when pulling, e.g. a docker secret. Ignored if `GIT_REMOTE_PULL_PRIVATE_KEY` is set |
| `GIT_REMOTE_PULL_URL_SECURE` | `False` | `True` | Set to `True` to derive the pull webhook URL from the `SECRET_KEY`. Recommended, the default `False` only exists for backwards compatibility with webhook URLs generated by older releases |

### Security

| Variable           | Default  | Description                                  |
|--------------------|----------|----------------------------------------------|
| `SECURITY_HEADERS` | `True`   | When enabled (default), the following HTTP response headers are set on every response: `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: same-origin`. Set to `False` if you need to embed the wiki in an iframe on a different origin or if your reverse proxy already sets these headers. |
| `WTF_CSRF_ENABLED` | `True`   | When enabled (default), all state-changing (POST) requests are protected with CSRF tokens. This prevents cross-site request forgery attacks. Set to `False` to disable CSRF protection (not recommended). |
| `WTF_CSRF_TIME_LIMIT` | `86400` | Time limit in seconds for CSRF tokens to be valid. Defaults to `86400` (24 hours). If users report form submission errors after leaving pages open for extended periods, consider increasing this value. |

### Mail configuration

An Otter Wiki is using [Flask-Mail](https://flask-mail.readthedocs.io/en/latest/).

| Variable         | Default | Example         | Description                                  |
|------------------|---------|-----------------|----------------------------------------------|
| `MAIL_DEFAULT_SENDER` | `'otterwiki@YOUR.ORGANIZATION.TLD'` | `'otterwiki@example.com'` | The sender address of all mails |
| `MAIL_SERVER`    | `''`    | `'smtp.googlemail.com'` | The smtp server address              |
| `MAIL_PORT`      | `''`    | `465`           | The smtp server port                         |
| `MAIL_USERNAME`  | `''`    | `'USERNAME'`    | Username for the mail account                |
| `MAIL_PASSWORD`  | `''`    | `'PASSWORD'`    | Password for the mail account                |
| `MAIL_USE_TLS`   | `False` | `True`          | Use TLS encryption                           |
| `MAIL_USE_SSL`   | `False` | `True`          | Use SSL encryption                           |

### Authentication configuration

| Variable         | Default | Example        | Description                                  |
|------------------|---------|----------------|----------------------------------------------|
| `AUTH_METHOD` | `''` | `'PROXY_HEADER'` | An empty value (or `'SIMPLE'`) uses the local database, see below. |

Per default an Otter Wiki uses a local database for storing authentication information.

#### Authentication with `PROXY_HEADER`s

With `AUTH_METHOD='PROXY_HEADER'` an Otter Wiki expects forwarded authentication headers to authenticate the user.

By default an Otter Wiki expects the headers
- `x-otterwiki-name`
- `x-otterwiki-email`
- `x-otterwiki-permissions`

to be set by the proxy service using forward authentication.
The headers `x-otterwiki-name` and `x-otterwiki-email` are used for receiving author information and `x-otterwiki-permissions` a comma separated list of permissions.

The header names can be customized via the following variables:

| Variable                    | Default                      | Description                                          |
|-----------------------------|------------------------------|------------------------------------------------------|
| `AUTH_HEADERS_USERNAME`     | `'x-otterwiki-name'`         | Header carrying the authenticated user's name        |
| `AUTH_HEADERS_EMAIL`        | `'x-otterwiki-email'`        | Header carrying the authenticated user's email       |
| `AUTH_HEADERS_PERMISSIONS`  | `'x-otterwiki-permissions'`  | Header carrying the authenticated user's permissions |


By default, the permissions that are accepted in the header `'x-otterwiki-permissions'` are: `READ`, `WRITE`, `UPLOAD` and `ADMIN`.
It is possible to use role-based permissions instead by overriding the following variables:

| Variable            | Default    | Description                                            |
|---------------------|------------|--------------------------------------------------------|
| `AUTH_ROLES_READ`   | `'READ'`   | List of roles that should have the `READ` permission   |
| `AUTH_ROLES_WRITE`  | `'WRITE'`  | List of roles that should have the `WRITE` permission  |
| `AUTH_ROLES_UPLOAD` | `'UPLOAD'` | List of roles that should have the `UPLOAD` permission |
| `AUTH_ROLES_ADMIN`  | `'ADMIN'`  | List of roles that should have the `ADMIN` permission  |

> The list of roles can be comma and/or space separated, e.g. `'Admin, User'` or `'Admin User'`

A simplified proof of concept can be found on github: [otterwiki/docs/auth_examples/header-auth](https://github.com/redimp/otterwiki/tree/main/docs/auth_examples/header-auth).

### Advanced configuration

This applies only when you create the `settings.cfg` manually. Create your
`settings.cfg` based upon the `settings.cfg.skeleton` and set the
variables fitting to your environment.

| Variable         | Default | Example         | Description                                  |
|------------------|---------|-----------------|----------------------------------------------|
| `SECRET_KEY`     | `'CHANGE ME'` | `'a random string of at least 16 characters'` | Choose a random string that is used to encrypt user session data |
| `REPOSITORY`     | `''` | `'/path/to/the/repository/root'` | The absolute path to the repository storing the wiki pages |
| `SQLALCHEMY_DATABASE_URI` | `'sqlite:///:memory:'` | `'sqlite:////path/to/the/sqlite/file'` | The absolute path to the database storing the user credentials |
| `LOG_LEVEL`      | `'INFO'` | `'DEBUG'`      | Set the log level to one of `'DEBUG'`, `'INFO'`, `'WARNING'`, `'ERROR'`. |
| `ADMIN_USER_EMAIL` | `''` | `'admin@example.com'` | If set, only the user with this email address will be granted admin privileges on sign-up. |
| `RENDERER_HTML_ALLOWLIST` | `''` | `'iframe,section'` | Comma-separated list of additional HTML tags allowed in rendered Markdown. Leave empty to use the default allowlist. |

For the `SQLALCHEMY_DATABASE_URI` see <https://flask-sqlalchemy.palletsprojects.com/en/2.x/config/#connection-uri-format>.

#### User UID running docker process

Per default in both the default and the `-slim` image the process running An Otter Wiki (and accessing the files in repository) is running with `uid=33`. 

##### UID in the default image

To change this when using the default image, please configure the environment variables `PUID` and `PGID`. For example to run as user with `uid=1000 gid=1000` use this `compose.yaml`:

```yaml
services:
  otterwiki:
    image: redimp/otterwiki:2
    restart: unless-stopped
    environment:
      PUID: 1000
      PGID: 1000
    ports:
      - 8080:80
    volumes:
      - ./app-data:/app-data
```

##### USER in the `-slim` image

The `-slim` image is running as unpriviliged user must therefore be configured differently: In the way docker intended, with configuring the [user](https://docs.docker.com/reference/compose-file/services/#user). For example to run as user with `uid=1000 gid=1000` use this `compose.yaml`:

```yaml
services:
  otterwiki:
    image: redimp/otterwiki:2-slim
    restart: unless-stopped
    user: 1000:1000
    ports:
      - 8080:8080
    volumes:
      - ./app-data:/app-data
```

Make sure that the configured `uid:gid` has read- and write permissions to volume mounted as `/app-data`.

### Reverse Proxy and IPs

Running the docker container behind a reverse proxy will show only the IP of the reverse proxy in the log files. With setting `REAL_IP_FROM` to the ip address or network of the reverse proxy, the IPs of the connection clients will be logged.

| Variable         |  Example          | Description                                  |
|------------------|-------------------|----------------------------------------------|
| `REAL_IP_FROM`   | `'172.20.0.0/24'` | Configure wiki to respect `X-Real-IP` header in the requests coming from this IP or network. |
