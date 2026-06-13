# Pergunta 13 - Implementação 
arquivo: criartarefa.robot

comando
`robot criartarefa.robot`

localizadores utilizados:
elemento|localizador
---|---
botao nova consulta|id=open-modal-btn
modal|id=appointment-modal
campo titulo|id=app-title
select tipo|id=app-tipo
campo horario|id=app-time
campo medico/local|id=app-agent
campo responsavel|id=app-responsible
botao salvar|css=#appointment-form button[type='submit']
botao fechar modal|css=.close-modal