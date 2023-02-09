(i didn't know where else to write this so i'm dumping this info here).

# sloop

sloop is nintendo's gba emulator for the switch.

## roms

the roms included are lz4 compressed. specifically with these params `lz4 rom -9 --content-size`

you can repackage any rom you like and change the compression level to whatever. there's no checksums with both the compressed / uncompressed roms. you can also replace the .png files. the size of the png files dont seem to matter either.

another thing that doesnt matter is the save type per game. ie, some games are eeprom, others are sram etc. you can overwrite an eeprom game with a sram game without any issue, so it doesnt look like sloop uses a lut for the save type.

## adding new games

to add new games, you need to add a new entry in the .titlesdb file. ideally, someone (that isn't lazy like me) will write a nice gui wrapper around adding new entries.

## accuracy

here are some tests i ran for accuracy testing. overall, sloop does *very* well. good job nintendo!

### [suite](https://github.com/mgba-emu/suite)

![2023020922575700-51944F40F35BE3688F8FD0D8CFE910FD](https://user-images.githubusercontent.com/47043333/217959511-b82c5a97-9417-45ad-9ea1-4a76ff97d0d6.jpg)
![2023020922583100-51944F40F35BE3688F8FD0D8CFE910FD](https://user-images.githubusercontent.com/47043333/217959542-961b2113-4051-49f1-b32e-610ad2399dc8.jpg)
![2023020922582600-51944F40F35BE3688F8FD0D8CFE910FD](https://user-images.githubusercontent.com/47043333/217959547-3b0cb079-2966-4854-bcf0-f61c740cb239.jpg)
![2023020922582100-51944F40F35BE3688F8FD0D8CFE910FD](https://user-images.githubusercontent.com/47043333/217959549-672ccec2-b1b8-4da1-acb4-194345bc2c1a.jpg)
![2023020922581800-51944F40F35BE3688F8FD0D8CFE910FD](https://user-images.githubusercontent.com/47043333/217959550-05583fb4-e671-417e-9a13-55a352c96b83.jpg)
![2023020922581600-51944F40F35BE3688F8FD0D8CFE910FD](https://user-images.githubusercontent.com/47043333/217959553-93c301f0-100f-4642-be43-c975b71eff8e.jpg)
![2023020922581400-51944F40F35BE3688F8FD0D8CFE910FD](https://user-images.githubusercontent.com/47043333/217959556-f2f414b2-8b58-460d-b4da-c462c65b9152.jpg)
![2023020922581200-51944F40F35BE3688F8FD0D8CFE910FD](https://user-images.githubusercontent.com/47043333/217959560-3283ec6a-95e8-4e30-a492-e548d7b202e1.jpg)
![2023020922580900-51944F40F35BE3688F8FD0D8CFE910FD](https://user-images.githubusercontent.com/47043333/217959564-a3801e0f-86a1-4094-b83b-078f671d9e9d.jpg)
![2023020922580700-51944F40F35BE3688F8FD0D8CFE910FD](https://user-images.githubusercontent.com/47043333/217959566-23cd7b15-ec12-46e1-9eb0-bdf5d597c381.jpg)
![2023020922580400-51944F40F35BE3688F8FD0D8CFE910FD](https://user-images.githubusercontent.com/47043333/217959569-7aecad6f-f29d-471b-b34c-280a098ae091.jpg)
![2023020922580000-51944F40F35BE3688F8FD0D8CFE910FD](https://user-images.githubusercontent.com/47043333/217959570-745ccb77-9501-4008-a085-b2cc873581d7.jpg)


### ags-30
![2023020923094800-51944F40F35BE3688F8FD0D8CFE910FD](https://user-images.githubusercontent.com/47043333/217959597-8329253d-590f-48fa-adda-4309d81c10d2.jpg)

https://youtu.be/LcZh57Vypwo

### [AGBEEG](https://github.com/GhostRain0/AGBEEG-Aging-Cartridge/releases/tag/v0.0.2)
![2023020923330100-51944F40F35BE3688F8FD0D8CFE910FD](https://user-images.githubusercontent.com/47043333/217962341-24951a8d-267f-4850-9c54-ec392135b2c5.jpg)

