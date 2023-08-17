# Presets

## Change msg_reactions and variables
### Direct access with Presets + class + group + id
    local p = Presets.CharacterEffectCompositeDef.System.ClaustrophobiaChecked

    -- Can also change member variables here
    p.Description = T('Description')
    p.DisplayName = T('Name')

    -- Replace all MsgReaction with your own handlers
    p.msg_reactions = {
      PlaceObj("MsgReaction", {
        -- bla
      })
    }

    -- IMPORTANT: Reload the handlers with this here
    ReloadMsgReactions()

### Alternative way with ForEachPreset
    ForEachPreset('CharacterEffectCompositeDef', function(p)
      if p.id == 'ClaustrophobiaChecked' then
      
        -- Can also change member variables here
        p.Description = T('Description')
        p.DisplayName = T('Name')
        
        -- Replace all MsgReaction with your own handlers
        p.msg_reactions = {
          PlaceObj("MsgReaction", {
            -- bla
          })
        }

        -- IMPORTANT: Reload the handlers with this here
        ReloadMsgReactions()
      end
    end)

## Change Preset Parameters
    local action = CombatActions.BurstFire
    local params = action.Parameters
    local param = table.find_value(params, 'Name', 'dmg_penalty')

    param.Value = -40

    action:PostLoad()

action:PostLoad() is the thing that will cause the Preset Parameter Cache to be updated for this preset

## Set Preset Parameters on own PlaceObj[
    WeaponComponentEffects.FasterWeaponReady:PostLoad()

action:PostLoad() is the thing that will cause the Preset Parameter Cache to be updated for this preset. Even for your own preset.

## Safest PlaceObj FirstLoad
    if FirstLoad then
      PlaceObj(bla)
    end

## Safe PlaceObj for rapid change/edit cycle
    local cthPresets = Presets.ChanceToHitModifier.Default
    if cthPresets.ASniperRifleShot then
      cthPresets.ASniperRifleShot:Done()
    end

    PlaceObj('ChanceToHitModifier', {
      -- bla
      group = "Default",
      id = "ASniperRifleShot",
    })

    cthPresets.ASniperRifleShot:SortPresets()

# Cleanup Code on Disable Mod (Uninstall Routine)
## Simple Example
    function OnMsg.ReloadLua()
      local isBeingDisabled = not table.find(ModsLoaded, 'id', CurrentModId)
      if isBeingDisabled then
        print('OH NO I AM BEING DISABLED :-( THIS IS A SAD DAY')
      end
    end

## Example: On Disable remove Preset
    function OnMsg.ReloadLua()
      local isBeingDisabled = not table.find(ModsLoaded, 'id', CurrentModId)
      if isBeingDisabled then
        if Presets.ChanceToHitModifier.Default.ASniperRifleShot then
          Presets.ChanceToHitModifier.Default.ASniperRifleShot:Done()
        end
      end
    end

# Hook/Wrap/Modify methods
## Chain an original function

With Global variable

    if not audaOrigSpawnMilitia then
      audaOrigSpawnMilitia = SpawnMilitia
    end

    function SpawnMilitia(...)
      -- [..]
    end
    
Alternative:

    if FirstLoad then
      local audaOrigSpawnMilitia = SpawnMilitia

      function SpawnMilitia(...)
      -- [..]
      end
    end
