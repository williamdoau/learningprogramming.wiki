
***
# Create VM using PowerShell
New-AzVM `
-ResourceGroupName "azurecourse" `
-Location "australiasoutheast" `
-Name "windows-b1ms" `
-VirtualNetworkName "azurecourse-vnet" `
-SubnetName "default" `
-PublicIpAddressName "windows-b1ms-ip" `
-DomainNameLabel "default" `
-AllocationMethod "Dynamic" `
-SecurityGroupName "windows-b1ms-nsg" `
-OpenPorts 3389,80,443 `
-Image "Win2016Datacenter" `
-Size "Standard_B1ms"

### Create Web App with PowerShell
Connect-AzAccount
New-AzResourceGroup -Name "webapp-resourcegroup" -Location "Australia Southeast"
New-AzAppServicePlan -ResourceGroupName "webapp-resourcegroup" -Location "Australia Southeast" -Name "webapp-appserviceplan" -Tier "Free"
New-AzWebApp -Name "webapp-webappsite" -AppServicePlan "webapp-appserviceplan" -ResourceGroupName "webapp-resourcegroup" -Location "Australia Southeast"
Remove-AzResourceGroup -Name "webapp-resourcegroup"

### Create Web App with CLI
az login
az group create --name "webapp-resourcegroup" --location "Australia Southeast"
az appservice plan create --resource-group "webapp-resourcegroup" --location "Australia Southeast" --name "webapp-appserviceplan" --sku "FREE"
az webapp create --name "webapp-webappsite" --plan "webapp-appserviceplan" --resource-group "webapp-resourcegroup"
az group delete --name "webapp-resourcegroup"

### Create & Deploy Web App with CLI
az webapp up --name "webapp-webappsite" --html --location "Australia Southeast" --sku "FREE"
az webapp up --name "webapp-webappsite" --html --plan "webapp-appserviceplan" --resource-group "webapp-resourcegroup" --location "Australia Southeast" --sku "FREE"

### Create & Deploy Web App with CLI
az login
az group create --name "webapp-resourcegroup" --location "Australia Southeast"
az appservice plan create --resource-group "webapp-resourcegroup" --location "Australia Southeast" --name "webapp-appserviceplan" --sku "FREE"
az webapp create --name "webapp-webappsite" --plan "webapp-appserviceplan" --resource-group "webapp-resourcegroup"
az webapp up --name "webapp-webappsite" --html --plan "webapp-appserviceplan" --resource-group "webapp-resourcegroup"
az group delete --name "webapp-resourcegroup"
