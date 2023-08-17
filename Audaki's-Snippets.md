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

    -- First: Set in Preset
    for _, param in ipairs(CombatActions.GrizzlyPerk.Parameters) do
      if param.Name == 'rechargeTime' then
        param.Value = 10
      end
    end

    -- Second: Set in Preset Cache
    g_PresetParamCache[CombatActions.GrizzlyPerk]['rechargeTime'] = 10

## Set Preset Parameters on own PlaceObj
    g_PresetParamCache[WeaponComponentEffects.FasterWeaponReady] = {
      ready_ap = 1
    }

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
