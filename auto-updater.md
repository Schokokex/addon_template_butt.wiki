```cmd
@echo off
cd %~dp0
SETLOCAL

echo DOWNLOAD GIT
wsl rm -rf addon_template_butt
wsl rm -rf addon_template_butt_nerd
wsl git clone ssh://git@github.com/Jochnickel/addon_template_butt
wsl cp -r "./addon_template_butt" "./addon_template_butt_nerd"; cd addon_template_butt_nerd; git checkout nerd; git pull

echo UPDATE NERD FILES
wsl cp "/mnt/c/Program Files (x86)/Steam/steamapps/common/dota 2 beta/content/dota/maps/dota.vmap" "./addon_template_butt_nerd/content/dota_addons/addon_template_butt/maps/dota.vmap"
wsl cp "/mnt/c/Program Files (x86)/Steam/steamapps/common/dota 2 beta/game/dota/scripts/npc/npc_abilities.txt" "./addon_template_butt_nerd/game/dota_addons/addon_template_butt/scripts/npc/abilities.txt"
wsl cp "/mnt/c/Program Files (x86)/Steam/steamapps/common/dota 2 beta/game/dota/scripts/npc/npc_heroes.txt" "./addon_template_butt_nerd/game/dota_addons/addon_template_butt/scripts/npc/heroes.txt"
wsl cp "/mnt/c/Program Files (x86)/Steam/steamapps/common/dota 2 beta/game/dota/scripts/npc/npc_units.txt" "./addon_template_butt_nerd/game/dota_addons/addon_template_butt/scripts/npc/units.txt"
wsl wget https://raw.githubusercontent.com/SteamDatabase/GameTracking-Dota2/master/game/dota/pak01_dir/scripts/npc/items.txt -O "./addon_template_butt_nerd/game/dota_addons/addon_template_butt/scripts/npc/items.txt"
wsl wget https://raw.githubusercontent.com/SteamDatabase/GameTracking-Dota2/master/game/dota/pak01_dir/scripts/npc/neutral_items.txt -O "./addon_template_butt_nerd/game/dota_addons/addon_template_butt/scripts/npc/neutral_items.txt"
wsl wget https://raw.githubusercontent.com/SteamDatabase/GameTracking-Dota2/master/game/dota/pak01_dir/scripts/npc/activelist.txt -O "./addon_template_butt_nerd/game/dota_addons/addon_template_butt/scripts/npc/herolist.txt"

wsl cd addon_template_butt_nerd; git add .; git commit -m "Auto-Updated files from https://github.com/SteamDatabase/GameTracking-Dota2"; git push

echo CLEAN MASTER
wsl rm -rf addon_template_butt/content
wsl rm -rf addon_template_butt/game

wsl mkdir -p "addon_template_butt/content/dota_addons/addon_template_butt/maps"
wsl mkdir -p "addon_template_butt/content/dota_addons/addon_template_butt/sounds"
wsl mkdir -p "addon_template_butt/content/dota_addons/addon_template_butt/soundevents"

echo COPY MASTER FILES
wsl cp -r ./addon_template_butt_nerd/content/dota_addons/addon_template_butt/maps/*  ./addon_template_butt/content/dota_addons/addon_template_butt/maps
wsl cp -r ./addon_template_butt_nerd/content/dota_addons/addon_template_butt/sounds/*  ./addon_template_butt/content/dota_addons/addon_template_butt/sounds
wsl cp -r ./addon_template_butt_nerd/content/dota_addons/addon_template_butt/soundevents/*  ./addon_template_butt/content/dota_addons/addon_template_butt/soundevents
wsl cp -r ./addon_template_butt_nerd/game  ./addon_template_butt/game

echo UPLOAD MASTER
cd addon_template_butt
wsl git add .; git commit -m "Auto-Commit generated from https://github.com/Jochnickel/addon_template_butt/tree/nerd"; git push
cd ..

echo DONE
timeout /T 15