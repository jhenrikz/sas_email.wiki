***
* SAS GUIDE - Program send e-mail
* BR_ZOMER - jun2021                                 
***
%macro GeraEmail();<BR>
	TITLE " ";<BR>
	options emailsys=smtp emailhost='smtp.?????.com' emailport=25;<BR>
	FILENAME OUTPUT EMAIL<BR>
	SUBJECT = "SEU CABECALHO"<BR>
	attach=("endereco/nome_anexo.xlsx" content_type="application/xlsx")<BR>
	FROM = "remetente@remetente.com.br"<BR>
	TO=('destinatario1@remetente.com.br', 'destinatario2@remetente.com.br')<BR>
	cc=('destinatario3@remetente.com.br', 'destinatario4@remetente.com.br')<BR>
	type='text/html'<BR>
	CT ='text/html';<BR>
	ods html body=OUTPUT<BR>
	style=htmlblue;<BR>
	ods escapechar='^';<BR>
	ODS TEXT="^S={font_face='Arial' font_size=3 fontweight=Medium foreground=black}Prezados,";<BR>
	ODS TEXT=" ";<BR>
	ODS TEXT="^S={font_face='Arial' font_size=3 fontweight=Medium foreground=black}Segue com seu texto....";<BR>
	ODS TEXT="^S={font_face='Arial' font_size=3 fontweight=Medium foreground=black}o quanto precisar .....";<BR>
	ODS TEXT=" ";<BR>
	ODS TEXT=" ";<BR>
	ODS TEXT=" ";<BR>
	ODS TEXT="^S={font_face='Arial' font_size=3 fontweight=Medium foreground=black}Atenciosamente,";<BR>
	ODS TEXT=" ";<BR>
	ODS TEXT="^S={font_face='Arial' font_size=3 fontweight=Medium foreground=black}---------------------------------------------------------------------------------------------------------------------------------------------";<BR>
	ODS TEXT="^S={font_face='Arial' font_size=2 fontweight=Medium foreground=black}Esta é uma mensagem automática do sistema SAS. Não é necessário responder.";<BR>
	ODS TEXT="^S={font_face='Arial' font_size=3 fontweight=Medium foreground=black}---------------------------------------------------------------------------------------------------------------------------------------------";<BR>
	ods html close;<BR>
%mend GeraEmail;<P>

%GeraEmail();

***
