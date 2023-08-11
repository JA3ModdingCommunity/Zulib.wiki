# Assorted Snippets by Audaki

## Change msg_reactions and other variables in Presets
    ForEachPreset('CharacterEffectCompositeDef', function(p)
      if p.id == 'ClaustrophobiaChecked' then
      
        -- Can Change members here
        p.Description = T('Description')
        p.DisplayName = T('Name')
        
        p.msg_reactions = {
          PlaceObj("MsgReaction", {
            -- bla
          })
        }

        ReloadMsgReactions()

        print('hook done')
      end
    end)

## Change Preset Parameters
    for _, param in ipairs(CombatActions.GrizzlyPerk.Parameters) do
      if param.Name == 'rechargeTime' then
        param.Value = 10
      end
    end
    g_PresetParamCache[CombatActions.GrizzlyPerk]['rechargeTime'] = 10

## Safest PlaceObj with FirstLoad
    if FirstLoad then
      PlaceObj(bla)
    end

## Safe PlaceObj with rapid change/edit cycle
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