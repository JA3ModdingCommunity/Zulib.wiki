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

## Set Preset Parameters on own PlaceObj
    WeaponComponentEffects.FasterWeaponReady:PostLoad()

This is probably only needed when your original PlaceObj didn't go the correct way

## Safest PlaceObj FirstLoad (only non-composites!)
    if FirstLoad then
      PlaceObj(bla)
    end

## Safe PlaceObj for rapid change/edit cycle (only non-composites!)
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

## Proper PlaceObj for CompositeDef presets

    -- Still needs code to handle reload lua and uninstall
    
    UndefineClass("ExamplePerk")
    DefineClass.ExamplePerk = {
      __parents = {"Perk"},
      __generated_by_class = "CharacterEffectCompositeDef",
      object_class = "Perk",
      DisplayName = T(875337188421, "Bond"),
      Description = T(459288741024, "Bond Description"),
      Icon = "UI/Icons/Perks/Bond",
      Tier = "Personality"
    }
    
    function OnMsg.ClassesBuilt()
      PlaceObj('CharacterEffectCompositeDef', {
        'Group', "Perk-Personality",
        'Id', "ExamplePerk",
        'SortKey', 10,
        'object_class', "Perk",
        'Parameters', {
          PlaceObj('PresetParamNumber', {
            'Name', "testParam",
            'Value', 7,
            'Tag', "<testParam>",
          }),
        },
        'DisplayName', T(875337188421, "Bond"),
        'Description', T(459288741024, "Bond Description"),
        'Icon', "UI/Icons/Perks/Bond",
        'Tier', "Personality",
      })
    end

# Cleanup Code on Disable Mod (Uninstall Routine)
## Simple Example
    function OnMsg.ReloadLua()
      local isBeingDisabled = not table.find(ModsLoaded, 'id', CurrentModId)
      if not isBeingDisabled then
        return
      end
      print('OH NO I AM BEING DISABLED :-( THIS IS A SAD DAY')
    end

## Example: On Disable remove Preset
    function OnMsg.ReloadLua()
      local isBeingDisabled = not table.find(ModsLoaded, 'id', CurrentModId)
      if not isBeingDisabled then
        return
      end
      if Presets.ChanceToHitModifier.Default.ASniperRifleShot then
        Presets.ChanceToHitModifier.Default.ASniperRifleShot:Done()
      end
    end

# Hook/Wrap/Modify methods
## Chain an original function

With Global variable

    if not Unit.audaOrigCalcCritChance then
      Unit.audaOrigCalcCritChance = Unit.CalcCritChance
    end

    Unit.CalcCritChance = function(self, weapon, target, aim, attack_pos, target_spot_group, action)
      if IsKindOf(target, "Unit") and target:HasPerk("CritChanceLowerPerk") then
        return self:GetBaseCrit(weapon) * 0.5 -- Reduce crit chance by 50% for targets with the "Eagle" perk
     end
     return self:audaOrigCalcCritChance(weapon, target, aim, attack_pos, target_spot_group, action)
    end
    
Alternative:

    if FirstLoad then
      local Unit.audaOrigCalcCritChance = Unit.CalcCritChance

      Unit.CalcCritChance(self, weapon, target, aim, attack_pos, target_spot_group, action)
        if IsKindOf(target, "Unit") and target:HasPerk("CritChanceLowerPerk") then
          return self:GetBaseCrit(weapon) * 0.5 -- Reduce crit chance by 50% for targets with the "Eagle" perk
        end
        return self:audaOrigCalcCritChance(weapon, target, aim, attack_pos, target_spot_group, action)
      end
    end
