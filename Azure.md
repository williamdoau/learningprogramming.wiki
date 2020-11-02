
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

# Create Web App with PowerShell
Connect-AzAccount
New-AzResourceGroup -Name "webapp-resourcegroup" -Location "Australia Southeast"
New-AzAppServicePlan -ResourceGroupName "webapp-resourcegroup" -Location "Australia Southeast" -Name "webapp-appserviceplan" -Tier "Free"
New-AzWebApp -Name "webapp-webappsite" -AppServicePlan "webapp-appserviceplan" -ResourceGroupName "webapp-resourcegroup" -Location "Australia Southeast"
