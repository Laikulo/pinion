# Pinion

## Project Status
Just a rough sketch of an idea, no code written, and everything is subject to change or abandonment.

## Use Case
Given a vendor who provides one or more pieces of equipment to an end user (possibly COTS), and said end user has a flat, or mostly flat network (thing c-store, not c-suite), allow the vendor to access their own devices over a secure connection, without allowing the vendor to attack other devices.

## Roles

### Vendor
A person/company/entity that provides CPE to users. Owner of the eqipment pinions will gate access to. Expected to be relativley farmiliar with network eqipment, but maybe not the internal operations of pinions.

### Customer
Recieves equipment from Vendor(s), the owner of the LANs on which the pinions will reside. Expected to be able to follow well-written instructions, and physically access the device (including scanning a printed QR code).

### Pinion (device)
A physical hardware device that acts as an access gateway to access Vendor-managed devices.

### Software Pinion
A software implementation of a pinion, only allows access to the local device.

### Virtual Pinion
A pinion implemented as a VM appliance.

### Gateway/Coordiator
The "concentrator" for pinions to connect to. Typucally operated by the Vendor.
Trusted to:
* Convey the Vendor's intent
* Provide vendor configuration data to pinions
* Provide firmware update packages to pinions

### Pinion Maintainers
The folks that maintain pinion:
Trusted to:
* Sign firmware bundles for released firmware
* Do other project maintnence
* Operate the Zero-Touch provisioning service

### Zero Touch Provisioning Service
A service
Trusted to:
* Inform pinions without an embedded vendor configuration file of the gateway to connect to.
* Inform Gateways of the public keys of pinions that will soon connect
* Store encrypted indentificaton blobs uploaded by managed pinions.

## "Production" mode
Because there is a large chance of abuse for a device like this, the project will only provide precompiled turnkey artifacts with a set of enabled options designed to make them harder to abuse:
* local identification: Pinions are expected to have a QR code on the device, that goes to a url in the form `id.$DOMAIN/HARDWARE_ID#KEY`. The web app will retrieve the ID blob from ZTP based on the hardware_id, and decrypt it with KEY. It will also provide the option to disable the device by signing a message with the key.
* local DNS kill switch: If TXT `disable._pinionvpn.$DOMAIN` exists (where `$DOMAIN` is the DHCP provided domain name). The pinion will make no communication to the ztp service, and will not start services. This is checked on boot only.
* (more to come)

## Acknowledgements
This was inspired by this blog post. I've not used the vendor's products, so I cannot speak how close their soloution is to mine. I've used a similar trick for my eqipment at family members homes in the past.

https://netrinos.com/blog/conflicting-subnets