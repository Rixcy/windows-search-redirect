# Set up Windows Search Redirect

[Back to the README](README.md)

![Win + S opens Windows Search. MSEdgeRedirect sends the query to your chosen engine in your default browser.](.github/route.svg)

## Set up the browser

These steps use Windows 11 and [MSEdgeRedirect 0.8.0.0](https://github.com/rcmaehl/MSEdgeRedirect/releases/tag/0.8.0.0). This project is an independent guide. The developer of MSEdgeRedirect supplies the installer.

### 1. Choose where web links open

Open **Start → Settings → Apps → Default apps**. Find your browser, click its name and choose **Set default**. The same steps work for Chrome, Firefox, Brave, Opera and Vivaldi. If the button is missing, [set the HTTP and HTTPS link types](https://support.microsoft.com/en-us/windows/apps/change-default-apps-in-windows) to your browser.

Open an ordinary link from another app to check. If Edge still opens, check those two settings first. The copy of Edge being redirected cannot also be the destination.

### 2. Get the installer

[Download MSEdgeRedirect.exe for Windows](https://github.com/rcmaehl/MSEdgeRedirect/releases/download/0.8.0.0/MSEdgeRedirect.exe). Open **File Explorer → Downloads**. If your browser saved the file elsewhere, press **Ctrl + J** in the browser and use the folder icon beside the download.

- **Only see a ZIP file or Setup.ini?** Those are project files. Use the download link above.
- **The download link didn’t start?** Open the [developer’s release page](https://github.com/rcmaehl/MSEdgeRedirect/releases/tag/0.8.0.0), expand **Assets** and select **MSEdgeRedirect.exe**.
- **Windows shows a warning?** This beta has no publisher signature. If Windows blocks it or you’re unsure about the file, stop. [Check the download](#verify-the-download) or ask someone you trust for help. On a managed PC, check with your administrator.

### 3. Open the setup wizard

Double-click **MSEdgeRedirect.exe**. Read the licence. If you agree, choose **I accept this license** and click **Next**.

Select **Active Mode** and click **Next**. Windows may ask for administrator permission. Review the prompt before continuing. Active Mode applies to everyone on the PC and can affect links from other apps.

Under **Active Mode Options**, leave **Edge Stable** ticked. This identifies the app Windows tries to open. Your browser choice from step 1 still applies.

## Choose the search engine

Windows chooses the browser. MSEdgeRedirect chooses where to send supported Bing web searches. The browser and engine are independent choices.

Look under **Additional Redirections** during installation, or open **MSER Settings** from Start afterwards. The **Bing Search** checkbox names the service you are replacing.

| To get these results | Set **Bing Search** to |
| --- | --- |
| Bing in your preferred browser | Off |
| Google, DuckDuckGo, Ecosia, Startpage or Yahoo | On, then select the engine |
| Brave Search in your browser | On, then select **Brave** |
| Another provider with a search URL | On, then select **Custom** |

![Example settings with Edge Stable and Bing Search ticked and Google selected in the search engine list.](.github/settings.svg)

In this example, **Edge Stable** is the browser Windows tries to launch. **Google** is where the search goes. The results open in your default browser.

<details>
<summary>My search engine isn’t listed</summary>

Select **Custom** and enter a trusted provider’s HTTPS search URL with `%query%` where the search terms go. For example, `https://duckduckgo.com/?q=%query%`.

</details>

Leave the other boxes alone to keep images, news, weather and PDFs as they are.

### Finish installing

Click **Install**. When you see **Installed Successfully**, keep **Create Start Menu Shortcuts** ticked and click **Finish**. You can now find **MSER Settings** by typing its name in Start. If you’re changing an existing setup, click **Update** instead.

**Switching browsers?** Change the Windows defaults. **Switching engines?** Change the provider in MSER Settings. It won't automatically follow your browser's address-bar preference. For example, you can use Chrome with DuckDuckGo, or Brave with Google. To match your address bar, look up the default engine in your browser's search settings and select the same one here.

## Try it

Press **Win + S**, type `northern lights forecast Iceland` and choose the option to search the web. Look for your preferred browser, the expected results provider and all four search words.

To test the redirect separately from the Windows search box, press **Win + R**, paste this line and press **Enter**.

```text
microsoft-edge:https://www.bing.com/search?q=northern%20lights%20forecast%20Iceland&form=WSBEDG
```

This deliberately starts with a Bing link addressed to Edge. With **Bing Search** off, expect Bing in your chosen browser. With it on, expect the provider you selected.

| What happened | What to check |
| --- | --- |
| Edge still opened | Confirm the HTTP and HTTPS defaults and the Edge channel selected in Active Mode. |
| The right browser opened Bing unexpectedly | Tick **Bing Search**, pick the provider and save. Try the test link again. |
| The address bar shows only the query | Check the provider on the results page. Some browsers hide the URL for searches. |
| The test link works, but the Start menu differs | Choose a web search result. Direct site links, previews and other Windows features can use different routes. |

### What changes when you search

Windows can send a result straight to Edge with a [special link](https://learn.microsoft.com/en-us/windows/apps/develop/launch/launch-default-app#microsoft-edge-uri-scheme). [MSEdgeRedirect](https://github.com/rcmaehl/MSEdgeRedirect) sends supported links to your default browser. Windows may still send search terms to Bing for suggestions before you open a result. To keep a query out of Windows Search, type it directly into your browser.

**Test coverage.** On Windows 11 Pro with MSEdgeRedirect 0.8.0.0, the test link opened Bing in Firefox with the engine override off and Google in Firefox with it on. The other pairings are examples. Windows builds and regional search experiences can vary.

If you want a shortcut that follows your browser's search preference, [PowerToys Run](https://learn.microsoft.com/en-us/windows/powertoys/run) offers a separate route. Press **Alt + Space**, type `??` followed by a space and your query, then press **Enter**.

## Verify the download

Check that the file came from the [developer’s release page](https://github.com/rcmaehl/MSEdgeRedirect/releases/tag/0.8.0.0). If Windows blocked the download, leave the protection in place.

<details>
<summary>Optional file check using PowerShell</summary>

For version **0.8.0.0**, open the folder containing the installer. Right-click a blank space, choose **Open in Terminal** and run this in PowerShell.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\MSEdgeRedirect.exe
```

Compare the **Hash** with the value in the [WinGet manifest for this version](https://github.com/microsoft/winget-pkgs/blob/master/manifests/r/rcmaehl/MSEdgeRedirect/0.8.0.0/rcmaehl.MSEdgeRedirect.installer.yaml).

```text
F3C4F9DE4553E9F88B71CE189D3D1234FA560D247443D4C2D417E3B6461CD36A
```

Stop if the values differ or Windows blocks the file. A matching hash verifies the download against the package listing. It cannot guarantee the software is safe.

</details>

## Undo the change

To keep your chosen browser and restore Bing, clear **Bing Search** in **MSER Settings** and save.

To remove the redirect entirely, open **Settings → Apps → Installed apps**, find **MSEdgeRedirect** and choose **… → Uninstall**. Use the [Windows uninstall process](https://support.microsoft.com/en-us/windows/apps/uninstall-or-remove-apps-and-programs-in-windows) so it can remove the system settings it created. Check your browser defaults afterwards.

## Configuration and credits

The optional [Setup.ini](Setup.ini) is for administrators following the [upstream deployment instructions](https://github.com/rcmaehl/MSEdgeRedirect/wiki/Deploying-MSEdgeRedirect). Skip it if you used the installer above. It targets Edge Stable, lets Windows choose the destination browser and keeps Bing by default.

To select a provider for the whole PC, replace `NoBing=False` under `[Settings]` with these lines. Substitute the provider name you want for `DuckDuckGo`.

```ini
NoBing=True
Search=DuckDuckGo
```

For a custom engine, use `Search=Custom` and add `SearchPath=https://duckduckgo.com/?q=%query%` with your own provider's URL. The [version 0.8.0.0 search handler](https://github.com/rcmaehl/MSEdgeRedirect/blob/0.8.0.0/Includes/_URLModifications.au3#L178-L248) lists the supported names and URL formats.

Robert Maehl and the [MSEdgeRedirect contributors](https://github.com/rcmaehl/MSEdgeRedirect/graphs/contributors) maintain the redirect software. This repository contains no installer, browser profile or copy of their source code.
