*************************************************
* JOSÉ HENRIK ZOMER                             *
* SAS GUIDE - Program send e-mail               *
* BR - jun2021                                  *
*************************************************
* Necessário ajustar o nome do servidor smtp    *
*      smtp.?????.com.br                        *
************************************************;

%macro GeraEmail();</br>
	TITLE " ";</br>
	options emailsys=smtp emailhost='smtp.?????.com' emailport=25;</br>
	FILENAME OUTPUT EMAIL</br>
	SUBJECT = "SEU CABECALHO"</br>
	attach=("endereco/nome_anexo.xlsx" content_type="application/xlsx")
	FROM = "remetente@remetente.com.br"
	TO=('destinatario1@remetente.com.br', 'destinatario2@remetente.com.br'
	cc=('destinatario3@remetente.com.br', 'destinatario4@remetente.com.br'))
	type='text/html'
	CT ='text/html';
	ods html body=OUTPUT
	style=htmlblue;
	ods escapechar='^';
	ODS TEXT="^S={font_face='Arial' font_size=3 fontweight=Medium foreground=black}Prezados,";
	ODS TEXT=" ";
	ODS TEXT="^S={font_face='Arial' font_size=3 fontweight=Medium foreground=black}Segue com seu texto....";
	ODS TEXT="^S={font_face='Arial' font_size=3 fontweight=Medium foreground=black}o quanto precisar .....";
	ODS TEXT=" ";
	ODS TEXT=" ";
	ODS TEXT=" ";
	ODS TEXT="^S={font_face='Arial' font_size=3 fontweight=Medium foreground=black}Atenciosamente,";
	ODS TEXT=" ";
	ODS TEXT="^S={font_face='Arial' font_size=3 fontweight=Medium foreground=black}---------------------------------------------------------------------------------------------------------------------------------------------";
	ODS TEXT="^S={font_face='Arial' font_size=2 fontweight=Medium foreground=black}Esta é uma mensagem automática do sistema SAS. Não é necessário responder.";
	ODS TEXT="^S={font_face='Arial' font_size=3 fontweight=Medium foreground=black}---------------------------------------------------------------------------------------------------------------------------------------------";
	ods html close;
%mend GeraEmail;

%GeraEmail();