Kowl Business provides authentication via OAuth using Google or GitHub (more providers and schemes will be added in the future). In order to enable OAuth authentication you must create an OAuth application for your organization first. This page guides you through the setup process.

> :triangular_flag_on_post: Some authentication integrations also allow syncing user permissions based on groups, which are managed within the login provider's ecosystem (e. g. GitHub teams). See [Permissions](https://github.com/cloudhut/kowl/wiki/Permissions) for more details.

## Google

### OAuth Provider Setup

This section guides you through the required steps to setup an OAuth application at Google.

#### 1. Create a Google Cloud project

If you do not already have a Google Cloud project you must create one first. Open Google Cloud's [Resource Manager](https://console.developers.google.com/cloud-resource-manager) and log into your account. Click "Create Project" and fill in the requested details.

![Create Google Cloud Project](https://github.com/cloudhut/kowl/blob/master/docs/assets/create-google-project.png)

You'll have a notification in the top right bar once your project has successfully been setup. This process may take a short while.

#### 2. Setup OAuth consent screen

When your Google Project is ready to be used go ahead and [setup an OAuth consent screen](https://console.cloud.google.com/apis/credentials/consent). Before proceeding with the setup make sure your desired project is chosen in the toolbar at the top. When it asks you for the User Type choose `External` unless you know Kowl will only be used by users within your organization.

![Create OAuth Consent Screen Google Cloud](https://github.com/cloudhut/kowl/blob/master/docs/assets/google-oauth-consent-setup.png)

Fill in the required fields. Below fields may give you an idea what to fill in:

- **Application Name:** Kowl Business
- **Application Logo:** Your company's or Kowl's logo
- **Scopes:** No additional scope is required
- **Authorized domains:** Add all top level domains under which Kowl will be accessible (e.g. `mycompany.com`)
- **Application Homepage link:** Link to Kowl Domain (e.g. `https://kowl.prod.mycompany.com`)
- **Application Privacy Policy link:** URL to your privacy policy

Save the consent screen afterwards.

#### 3. Generate OAuth credentials

Click [here](https://console.cloud.google.com/apis/credentials/consent) to create OAuth credentials. Choose application type `Web application`.

![Google OAuth Credentials setup](https://github.com/cloudhut/kowl/blob/master/docs/assets/google-oauth-credentials-setup.png)

You could use `Kowl Business` as Name for your OAuth client and you need to add a valid redirect URI. The realtive path to the callback handler for Google is `/login/callbacks/google`. If you host Kowl under `https://kowl.prod.mycompany.com` you need to authorize `https://kowl.prod.mycompany.com/login/callbacks/google` as redirect URI.

Once you've entered all details, proceed by clicking "Create". A dialog box will open which shows you the **Client ID** along with it's **Client Secret**. Copy both values to a safe and secure location before clicking the "OK" button to proceed. We'll need these credentials in the Kowl config.

#### 4. Google Groups Sync

Refer to permissions page?

### Configure Google OAuth
- Groups Setup
- Config

## GitHub

- OAuth Setup
- GitHub App Setup
- Config