---
id: "configure-google-drive-storage"
url: "total/configure-google-drive-storage"
title: "Configure Google Drive Storage"
productName: "GroupDocs.Total Cloud"
weight: 1
description: ""
keywords: ""
---

Follow these steps to connect a Google Drive account as a storage.

## Configure Google Cloud

1. Sign in to the [Google Cloud Console](https://console.cloud.google.com/) with the Google account that will authorize access to Drive.
2. Create a Google Cloud project, or select an existing project.
3. Open **APIs & Services > Library**, find **Google Drive API**, and click **Enable**.
4. Open **Google Auth Platform**. If prompted, click **Get started** and configure the app:
   * **Branding**: enter an app name and the required support and contact email addresses.
   * **Audience**: choose **Internal** only if the app is for users in your Google Workspace organization. Otherwise choose **External** and add the Google account you will connect as a test user while the app is in testing.
   * **Data Access**: configure the Drive access scopes required by your use of GroupDocs Cloud. Use only the access the integration needs. Google may require verification for some scopes before an external app can be used broadly.

   See Google's [OAuth consent configuration guide](https://developers.google.com/workspace/guides/configure-oauth-consent) for current details. For an external app left in **Testing**, Google can expire refresh tokens after seven days. For a persistent connection, publish the app and complete any verification Google requires for its scopes. See Google's [OAuth 2.0 documentation](https://developers.google.com/identity/protocols/oauth2) for token behavior.

5. In **Google Auth Platform > Clients**, click **Create client**.
6. Select **Web application**, enter a name, and add this exact URI under **Authorized redirect URIs**:

   `https://dashboard.groupdocs.cloud/storages/googledrive/callback`

7. Click **Create** and copy the generated **Client ID** and **Client secret**. Keep the secret private.

## GroupDocs Cloud Configuration

1. Open the [GroupDocs Cloud Dashboard](https://dashboard.groupdocs.cloud/) and go to [Storages](https://dashboard.groupdocs.cloud/storages).
2. Click **Create New Storage** and select [Google Drive Storage](https://dashboard.groupdocs.cloud/storages/googledrive/create).
3. Enter a storage name (for example, `MyGoogleStorage`), then enter the Google **Client ID** and **Client secret**.
4. Click **Generate Refresh Token** and sign in to the Google account whose Drive you want to connect. Review and allow the requested access.
5. Save the storage.

Use the storage by name in your API requests. For example:

`https://api.groupdocs.cloud/v2.0/conversion/info?FilePath=testfile.txt&StorageName=MyGoogleStorage`
