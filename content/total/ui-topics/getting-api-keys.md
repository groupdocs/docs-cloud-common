---
id: "getting-api-keys"
url: "total/getting-api-keys"
title: "Getting API Keys (Client Id and Client Secret)"
productName: "GroupDocs.Total Cloud"
weight: 3
description: "Find the Client Id and Client Secret (formerly App SID and App Key) for your GroupDocs Cloud application in the Dashboard."
keywords: "API keys, Client Id, Client Secret, App SID, App Key, AppSid, AppKey, client_id, client_secret, credentials"
---

To call the GroupDocs Cloud API, you need two values: a **Client Id** and a **Client Secret**. Every application in your account has its own pair.

You don't have to create an application first. Every account comes with a default application named **First App**, and its keys are ready to use.

{{< alert style="info" >}}
**Client Id** and **Client Secret** were previously called **App SID** and **App Key**. They are the same values. See [App SID and App Key](#app-sid-and-app-key) below.
{{< /alert >}}

## Find your Client Id and Client Secret

1. Sign in to the [Dashboard](https://dashboard.groupdocs.cloud).
2. In the left menu, open [Applications](https://dashboard.groupdocs.cloud/applications).
3. Click the name of your application. In a new account it is **First App**.

   ![Applications page in the GroupDocs Cloud Dashboard with the default First App](/total/images/DashboardApplications.png)

4. Scroll down to the **Client Credentials** section. Click the copy button next to **Client Id** and **Client Secret** to copy each value.

   ![Client Credentials section with Client Id and Client Secret fields](/total/images/ClientCredentials.png)

## App SID and App Key

Earlier versions of GroupDocs Cloud called these credentials **App SID** and **App Key**. Only the names changed: your Client Id is your App SID, and your Client Secret is your App Key.

The old names can still appear in SDK source code, code samples, older articles and forum posts:

| Dashboard name | Former name | Also seen as |
|---|---|---|
| Client Id | App SID | `AppSid`, `appSid`, `app_sid`, `client_id` |
| Client Secret | App Key | `AppKey`, `appKey`, `app_key`, `client_secret` |

## Keep your Client Secret private

The Client Secret gives access to your account's API quota and storage. Don't publish it in public repositories, client-side code or support requests.

If the secret has been exposed, open the application and click **Regenerate Client Secret** in the **Client Credentials** section. Then update every app and script that uses the old secret.

## Next steps

* [Authenticate API requests]({{< ref "total/overview-rest-api/authenticating-api-requests.md" >}}) with your Client Id and Client Secret.
* [Create more applications]({{< ref "total/ui-topics/creating-and-managing-application.md" >}}) to track usage or set limits separately for different projects.
