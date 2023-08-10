# Assorted Snippets by Audaki

## Change msg_reactions or other variables of certain Presets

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