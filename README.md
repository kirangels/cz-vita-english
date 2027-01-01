![Clock Zero banner](Clock%20Zero%20banner.png)

**Game ID:** PCSG00469

## Please note

- This patch was **translated with AI**, so some lines may sound odd or be inaccurate.
- A small amount of text is **still in Japanese**.
- You may run into errors or glitches.
- It has **only been tested on Vita3K**.

## How to patch

These are patches, not game files. You need your own copy of the game.

1. Find `GAME.cpk` (inside the `data` folder) and `eboot.bin` (in the main game folder) in your game folder (on Vita3K: `ux0/app/PCSG00469`).
2. Copy them somewhere else and **keep a backup**.
3. Open [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases).
4. Choose `GAME.cpk` as the original file and `GAME.xdelta` as the patch, then click **Apply patch**.
5. Repeat for `eboot.bin` with `eboot.xdelta`.
6. Make sure the patched files are still named `GAME.cpk` and `eboot.bin`.

## Play on Vita3K (tested)

1. Close Vita3K.
2. Put the patched files into `ux0/app/PCSG00469`, replacing the old ones in the same folders (`GAME.cpk` goes in `data`, `eboot.bin` goes next to the `data` folder).
3. Start the game.

## Play on a PS Vita (untested)

The Vita can't apply `.xdelta` files itself, so you need a computer for patching. You also need custom firmware, **VitaShell** and the **rePatch** plugin (plus **NoNpDrm** for game cards and official downloads).

1. In VitaShell, go to `ux0:app/PCSG00469`, press Triangle on the folder and choose **Open decrypted**.
2. Copy `GAME.cpk` and `eboot.bin` to your computer.
3. Patch them using the steps in **How to patch**.
4. Create the folder `ux0:rePatch/PCSG00469/`.
5. Put the patched files into it, using the same subfolders as in the game.
6. Reboot your Vita and start the game.
