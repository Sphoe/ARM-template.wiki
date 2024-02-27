Welcome to the ARM-template wiki!

{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "vmCount": {
      "type": "int",
      "defaultValue": 3,
      "metadata": {
        "description": "The number of Virtual Machines to create."
      }
    }
  },
  "resources": [
    {
      "type": "Microsoft.Compute/virtualMachines",
      "apiVersion": "2021-11-01",
      "name": "[concat('VM', copyIndex(1))]",
      "location": "West Europe",
      "copy": {
        "name": "vmCopy",
        "count": "[parameters('vmCount')]"
      }
    }
  ]
}