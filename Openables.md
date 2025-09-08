# Openables
Openables is a mod focused on loot-bag type of items. It implements various types, and even has some mod support preconfigured (ProgressionUtils).

Technically, every openables loot table can be changed using a datapack, however, the item quantity is hard coded.

Below, there will be images provided of the mod as well as a brief intro to editing the items and drops.

## The Base Mod
<img width="692" height="439" alt="{28C5DEE2-F60C-4CBB-9795-2BD0299F3729}" src="https://github.com/user-attachments/assets/0b26106d-d455-4de3-8b9d-a171cca1252f" />

<img width="1130" height="139" alt="{77AC48D2-213B-4040-AC0A-510D77583AD9}" src="https://github.com/user-attachments/assets/c44862f7-a556-4fde-a360-9b52f591d010" />

Currently, the mod adds various types of openables. The first type, is simply called Openables, and they are tiered Common through Legendary. As of the latest versions, these always drop 3 items each, from the _data/openables/tags/item_ folder matching them. Common for Common, Legendary for Legendary, etc.

<img width="940" height="129" alt="{CA2A00D0-4386-44FE-8D98-AE48805D3482}" src="https://github.com/user-attachments/assets/c6f1ade5-c414-4e39-9873-2aa59083e78f" />

Following that, is 3 that are hard-coded, and these give Spawn Eggs. One gives passive mobs, one gives hostile, and one rolls boss-like mobs.




<img width="653" height="88" alt="{90E999E1-1FAD-40CC-BDBF-6AF9CC08BF63}" src="https://github.com/user-attachments/assets/00144c48-0ae6-46e3-af7d-c3c062debf93" />
<img width="648" height="95" alt="{0C31371B-7E5F-48CB-BD7C-E38AF4CAEC2B}" src="https://github.com/user-attachments/assets/6e7d3f81-de81-4161-9388-97a04af5c465" />

Then we have the Mob Drop and Resource openables. These ones can be edited by editing the _mobdrop_ and _resource_ tags in _data/openables/tags/item_

## Gift Openables
Gifts are the newest addition to the mod, which drop more items based on the tier of Gift. These use the GIFT1, through GIFT5 tags in the tag folder to load their possible loot. These are merely just another type of openable added for pack makers who want to do things with them. I personally am using them for server-gifts on servers I host.
<img width="665" height="115" alt="{19913277-20CD-4898-B5A0-E4239ACDA8CA}" src="https://github.com/user-attachments/assets/745c594b-9679-42f6-8770-f3b56339674c" />




## Custom Openables
<img width="818" height="152" alt="{BB8EC7C8-37FF-45FF-965B-6D5E4D572D94}" src="https://github.com/user-attachments/assets/1d0343a9-f2a7-4680-8d97-736d0ee5b301" />


Currently, the mod has 10 hard-coded custom openables. These always drop 3 items, and can be edited in the lang file as shown in the image above. You can also change their assets, to make something like this:
<img width="418" height="129" alt="{E25FE25C-4C24-467B-B6F3-7C7FA11E6FDF}" src="https://github.com/user-attachments/assets/8a062c47-f705-4641-86c7-e6f8b62afa97" />


To customize them, you edit the lang file to give it your name and tooltip, and then you can also change the model by editing the _assets/openables/model/item_ json file that matches the openable in question. I recommend using blockbench to do this.
