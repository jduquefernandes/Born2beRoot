*This project has been created as part of the 42 curriculum by jduque-n.*

<details open>
<summary><h1>🖥️ Born2beRoot</h1></summary>

<p align="left">
  <img src="https://img.shields.io/badge/OS-Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white">
  <img src="https://img.shields.io/badge/Hypervisor-VirtualBox-2F61B4?style=for-the-badge&logo=virtualbox&logoColor=white">
  <img src="https://img.shields.io/badge/Web_Server-Lighttpd-3B6E8F?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABC1BMVEUAAADm7vPi5%2B3l7PLS2OHZ9vbk7PHj6/Dm7fLh6O3g5%2B3b4%2BPl7PHl7fLm7vPj6%2B/s8vbd5uzf5%2Bzf5%2Bvl7vLm7vLg5%2Bzm7fLf5%2Bvw9/ooYnzh6fDj6%2B/j7Ozf7%2B%2B3x9OUqLfm7vNKgZzl7fJcjKLo7/Tc4%2Bnj7fR%2Bmq7m7PKRorTf5%2B3l7fPm7/Tm7/Td5eqaqrnk6u5hiaHh6O3l7PHz%2B//n7fKRpbX0/P/j6u/n7/Pt9fvI09y/zdaquselt8WgssHw%2BP3r8vfq8ffW3%2BfT3eTDz9izws2drr2Zq7uWqbmNobL8///v9vrp8PXc5OrZ4ujO2uL2/v/c6PDX4%2By5xtG4xtCassBKhaKvQB8NAAAAM3RSTlMA9TAnFQbpgm5aRQz68u3b1s23oZuLiXh0YCMiIBsQ9PTk4uDg3NnSxLixq6CTkWRgTD9r8uO4AAABKElEQVQ4y83R11rCMBgG4IJM2coSEffeJmnSlk66yxD3/V%2BJsfWA0nHMd/rmz/PnC7PxedxO5fLlxShZ83utdyGbws2PJeomcaXUFERTbeST%2BHyqy%2BO5EL/hqHf6plmKDsluHOd6x2S2tCUAJ4VclA%2BKBTQDn/gLckAtR7lTRxPWUPCYBQDtrPOwUyc85ETsGNT5zH6Yt%2B5riAesLnvygjog/TC3M4QFdNz1LACpq61Vzt5VEZ1iXyWMRchRh/xqx0WE6BAHTcdz6Hp/Id3Q/dcEBuOKEbjQqDChFDVtbGMsLaDvXLTj50PXxRbggJ%2B4jm9k24T/Htvxk/I9p6v6QeW4Pzr6Obut0iN%2Bx3G5Ohkw2XYG8UHH0bwM/Bc/1KZ9JjXDUp7ZvPwCuLQ3ZEW40F0AAAAASUVORK5CYII=">
  <img src="https://img.shields.io/badge/Database-MariaDB-4FC3F7?style=for-the-badge&logo=mariadb&logoColor=white">
  <img src="https://img.shields.io/badge/Security-Fail2ban-C0392B?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACMAAAAhCAMAAABkz%2BJgAAAC9FBMVEUAAAAlKCdCq0QABwcBAQMAAAAAAAAADw8AAAAjFwqaentCq0RDrkUAAAAAAAA1W1sAAAAAAAAAAABGtUZBqUOKbm6HeXlEsUVCrENBqkNBqkJCrERAp0IEOztCqENBrEEmIhFgWVmSgYEKBwJ2e3tTZ2dBqUNAXV1LZmYcR0ciaSIoHwBHuEkKCAENJiZqZ2daXV0KNwoJBgM1mDhWZWVFYmJCqUL/////AABDrEVBqUMxgTMygzT/CAgBAQD/2U3//7szhTX%2BJCT/ygP9xQBEsUdXV0b%2B%2Bvr/7rCBgIFiYmJIuUo%2BoEA2jjg0iTb/LCz/GRkuJBcSFBD/EBD49/j/6Oj//LSTk5J7e3n%2BZ2ddXV3/V1dGtkn/REQ4kjr/1Tk1jDf/3BkaBwTBweLW1db/8b3/tLT/7KigoKGUmpuud3lzcXOSb0z/TEx9X0A6lzxAOzz/OzssfC89LR0VHR0HJQcKCwX/0wTx8PHq6evN09T/9M3LzM2vwsL/77eusLCMjK2rp6v/%2BKr/pKT/nJxyc5d9kJVbYYdlZYT/fn7qdHTfb3BlZWWckWH1YmFXV1neU1g%2BP1ZRT1JKvkyIaEc4SUb4OUL/NTVlSC9QSSolbyf/zxwbJRsMHAwJOAqEZwDTAAD6////8PDQ39/b3d27u9z/2Nj/1dXFxcX/w8OgsbGmpaX/jo6Cg4rag4O%2Bfn7/4XT/dHTSbG5ubGxBRmP/3V9oaF3tRVRlX0RjXkT/3jxoYDtNTDumnDVAPzEodCpUPSj/2yUyNySEGxsKEhIPRBDcCwtgTAn/4AHIowC4kABQQABqAADZ6ur/0dGrrNHhzMzjycm2yMimpsj/88SUlr%2B6urq3sbewsrTz56W2vp/e1pnpmZmqhoWgqoT/g4PufHzCs3rnenrQenrQvnjDc3NJTHOpnW17e2tXZmaCYWGrg1jLWFiZj1KZdlCEeU93bkvGSEgwMkhsZUeakkZ0WDojXCTCqx1KQRzWqQCWdgByWgDfpl0bAAAAN3RSTlMA/vAaslxGLQr8%2B%2BDJknx5alA3EPjt5NK2kGRRRkItGO7r6ePIqqigkWAI6%2BXT0M7JycW2rp56QaQMGwAAA6VJREFUOMtt0mVQG0EYgOGEQCgOdXd33y8XkkDcvY3TJFCKFylQd8dditXd3d3d3d3d//RyCbTM9J1v5mb2nrnbnTvS//IM6NKhQ//ubRrULlA8KPVFm87rsy0KdpIpo2OASzVMaz/Q3c8/0MMjiEqlBnl0Wx8PrhTzO3s6UZ8ntx8%2Bz3r/4fOOnTt3lxU90oDGEHlu%2Bcr7CgBTRyfyywoZPjwkxDn3MgAMwxCRYA0D4psSO/HYPXzyKOFIx4TcitEAxAsQGrdENBahSAYYhjgMtWz6FaFwgnDkhFE3dcVg2ghJi5A4kWwUITQTNDEUx6Z/TJ8wcvLkDVs3HPwew2AMQ/OgZNHLMWR1JkIoCbIDHKZsupDFYnEXsDh7c8G0cOLieZCUiJt8sQDNAEU/3AQdP7iVO2IEPpwv22HmqmtTFs%2BEGvsRNfMQQstA2QQ3/tU2Fpe1wDFvi%2BHOqhWr9bPnM2rsTOYUhIZpGN64cT%2B1awSHxXFMVjE8vhQxTXek6DAcs4/R4obBwJ9D8eLu4qTb0m229BN7t8PHSVFjdGIm8wzUvEIIrSTeFfj7hC2d%2B/PUr%2Brjpw9tAvbC8atRRJoDsZcj/IyWwaQGnU6erD6tIn/KezZn1hxvJUQiQVRUJpPJPAzKZQIlzO9BCkzr5d5pztXzS8PDw5eGz84G9oXoiQitiBWdnQFsCyiaNiA1DKKQ3Kdenjpr1ty5U%2BduiS2BYxeRqxkAjHU9SETuW3Ly8hNfGNfaD%2By7qwDlGuKjCiItwHjQjeTML28bn7%2BPz49OeR23x9sCoIk3bDSxAdjruvR0GX/jDj5/Dz8nOuVdXClZv6kEiNgG7wBSbYFG/bbNepHuRkpc4YEccVFszJvc3IynTbt7kuqiGhHRRFVcYYpYO3bJ%2BEmTZvclfvm6PBOdZryqMEEVi4im%2BJHqRWmvJdYjVAkJXmudRuRfj7QbVDGWWB%2BnSvjqFe004gGN/iGte9Mq8zM3i3TTpnmVltqjtNpxEdf16uRmf1G7ZhLpt6NHq6pSU1Mr1eq0CjK5ojK1qhyTNG9ba1oW0GRyq1Ums1rlwcnJyfvLy/fT5XIpDZO4uVA7Xx4WGuyIjodfQh3Rw2gYhvF8WhOmRYFZSncUKpeFjR49OkweTA%2BmWzHCFDQnTKNWvlIZfleKYTQiTBpGD8UJjWf2bdmz7mBd3SQSM4/misfDMInZTGvWsha4HtaiuY%2BPW%2BPGjd3wfHy7thjaitgv0R9bKFCkM6FJwQAAAABJRU5ErkJggg==">
</p>

> The first 42 curriculum project involving system architecture. It includes the generation of a Debian server inside a VirtualBox hypervisor, with established LVM partitions, a SSH protocol for port 4242, a simplified UFW firewall matched with a strong password rule set, a `monitoring.sh` script that broadcasts every 10 min and other extras.

## Summary

- [Description](#description)
- [Instructions](#instructions)
- [Evaluation](#evaluation)
- [Resources](#resources)

<details open>
<summary><h2>Description</h2></summary>

This project (Born2beRoot) constitutes an important step in learning the basis of how system administration is implemented at a root level. Using the basis of `sudo` commands locked to a current user and without the need for direct root access. any computer user can generate their own virtual machine with the right software. For this porject, the objective was to set up a Debian server (a distribution version of the Linux operating system) within a Virtual Machine software named VirtualBox [Oracle] (Type 2 hypervisor), withn o specificc graphical interface. The system assembled had to obey to very strict rules (only mandatory section): specified envcrypted LVM (Logical Volume Management) partitions as illustrated below, enabling of a security model for protection (AppArmor), a SSH service assigned to port 4242 (4241 host access to avoid access conflicts through same door), a command-line tool used to define firewall policies to be defined (UFW), a very strong password policy (details on next section), a `sudo` policy that defined which users can login the system and a personalized `monitoring.sh` script that broadcasts system details every 10 minutes (by crontab).

This project also included the completion of the extra assignments, which included:

- Optimized encryption of LVM with this specific format:
<br>
<p>
  <img src="born_images/encrypted_lvm.png" alt="Partition layout" width="600">
</p>
- Setting up a functional WordPress website using lighttpd as a web server assembler, MariaDB as the default database management system and PHP [Preprocessor] as a scripting language to facilitate the creation of the website that lighttpd hosts.

- Setting up a service of your choice (except NGINX / Apache2!). For my case, I opted to install and implement Fail2ban as a simple method to augment my system's security, by adding a layer of protection that prevents forced entry by brute force using infinite attempts to access.

This repository only contains a README and a signature.txt with the SHA-1 of the virtual disk, which serves only to confirm the authenticity of the VM upon evaluation, as it is forbidden from accessing the complete VM upon completion of the assignemnt, and the SHA-1 cconfirms that the VM remains unnaccessed.

</details>

<details>
<summary><h2>Instructions</h2></summary>
</details>

<details>
<summary><h2>Evaluation</h2></summary>
</details>

<details>
<summary><h2>Resources</h2></summary>
</details>
