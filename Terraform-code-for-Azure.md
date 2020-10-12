# Terraform Code:
Note: Please review variable declaration files "variables.tf & variables.tfvars"

***

## Step1: Declaring provider information for azure
## Filename: provider.tf

### Code:

provider "azurerm" {

  version = "=2.20.0"

  features {}

}

resource "azurerm_resource_group" "rg" {

  name     = var.rgname

  location = var.location

}


***


## Step2: Setup network profile - 1 Vnet 3 Subnets  

### Code:

####Creating Virtual Network`

resource "azurerm_virtual_network" "vnet" {

  name                = var.virtual_network_name

  location            = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

  address_space       = ["10.0.0.0/16"]

}

####Create Subnet 

resource "azurerm_subnet" "subnet" {

  count                = var.subnet_counter

  name                 = "subnet${count.index + 1}"

  resource_group_name  = azurerm_resource_group.rg.name

  virtual_network_name = azurerm_virtual_network.vnet.name

  address_prefixes     = ["10.0.${count.index + 1}.0/24"]

  `# network_security_group_id = azurerm_network_security_group.nsg.id`

}


####Create Public IPaddress

resource "azurerm_public_ip" "Public-Ip" {

  count               = var.vm_count

  name                = "public-ip-${count.index + 1}"

  location            = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

  allocation_method   = "Dynamic"

}

####Create Network Interface

resource "azurerm_network_interface" "NIC" {

  count               = var.vm_count

  name                = "ethernet${count.index + 1}"

  location            = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

  ip_configuration {

    name                          = "Ipaddress${count.index + 1}"

    subnet_id                     = azurerm_subnet.subnet[count.index].id

    private_ip_address_allocation = "Static"

    private_ip_address   = "10.0.${count.index + 1}.11"

    public_ip_address_id = azurerm_public_ip.Public-Ip[count.index].id

  }

}


#####Create Network Security Rule

resource "azurerm_network_security_group" "nsg" {

  name                = "Network-Security-Rule"

  location            = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

  security_rule {

    name                       = "SSH"

    priority                   = 1001

    direction                  = "Inbound"

    access                     = "Allow"

    protocol                   = "Tcp"

    source_port_range          = "*"

    destination_port_range     = "22"

    source_address_prefix      = "*"

    destination_address_prefix = "*"

  }

  security_rule {

    name                       = "RMQ"

    priority                   = 2001

    direction                  = "Inbound"

    access                     = "Allow"

    protocol                   = "Tcp"

    source_port_range          = "*"

    destination_port_range     = "15672"

    source_address_prefix      = "*"

    destination_address_prefix = "*"

  }

}

####Associating Network Security Rule with Subnet

resource "azurerm_subnet_network_security_group_association" "nsg-association" {

  count                     = var.subnet_counter

  subnet_id                 = azurerm_subnet.subnet[count.index].id

  network_security_group_id = azurerm_network_security_group.nsg.id

}


***

## Step3: Creating Virtual Machines

### Code:

resource "azurerm_virtual_machine" "vm" {

  count    = var.vm_count

  name     = "node0${count.index + 1}"

  location = azurerm_resource_group.rg.location

`#Disabling Zones`

 ` # zones = [[count.index+1]]`

  resource_group_name   = azurerm_resource_group.rg.name

  network_interface_ids = [azurerm_network_interface.NIC[count.index].id]

  vm_size               = var.vm_size


  storage_image_reference {

    publisher = "${var.storage_image_reference[0]}"

    offer     = "${var.storage_image_reference[1]}"

    sku       = "${var.storage_image_reference[2]}"

    version   = "${var.storage_image_reference[3]}"

  }


  storage_os_disk {

    name              = "node0${count.index + 1}-Data-Disk"

    managed_disk_type = "${var.storage_os_disk[0]}"

    create_option     = "${var.storage_os_disk[1]}"

    caching           = "${var.storage_os_disk[2]}"

  }

  os_profile {

    computer_name  = "node0${count.index + 1}"

    admin_username = var.admin_username

  }


  os_profile_linux_config {

    disable_password_authentication = true

    ssh_keys {

      key_data = file("${var.local_public_ssh_key}")

      path     = "${var.public_ssh_key_path}"

    }

  }


}
