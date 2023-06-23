This tutorial will guide you through installing a 3rd party visualizer in PsiStudio.

## Step 1.
You need to get a working PsiStudio installation. You can find a guide on [Microsoft's wiki](https://github.com/microsoft/psi/wiki).

## Step 2.
Get yourself the latest version of this plugin. Every version is available from the [release page](https://github.com/clemg/psi/releases) on this repository.

## Step 3.
Once PsiStudio is started, look for the gear icon in the top menu bar. Clicking this icon will open the "Psi Studio Settings" page.

Inside your Psi Studio source folder, replace the Microsoft.Psi.Visualization.Windows.dll file under `psi\Sources\Visualization\Microsoft.Psi.Visualization.Windows\bin\{Debug|Release|Distribution}\net472\Microsoft.Psi.Visualization.Windows.dll`

Find the "Additional Assemblies" menu and add a new line containing the full path to the downloaded .dll file.

## Step 4.
Save the settings and restart Psi Studio