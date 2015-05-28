Welcome to the syllables.pl wiki!

struct:
`
([wzWZ]\s+)*	<< w+domu / z+nosa (dołącza do sylaby)
(
	(		<< później
		(\b|[bknwBKNW])?	<< początek słowa lub spółgłoski z grupy...
		[aeioyAEIOY]{1}[lmnrLMNR]{1}	<< 1 samogłoska i jedna spółgłoska z grupy...
		(?=[bcćdfghjklłmńnpqrsśtvwzżźBCĆDFGHJKLŁMŃNPQRSŚTVWZŻŹ]+)	<< ...aż do kolejnej spółgłoski ale już bez niej
	)|(		<< lub
		([bcćdfghjklłmńnpqrsśtvwzżźBCĆDFGHJKLŁMŃNPQRSŚTVWZŻŹ])*		<< spółgłoski
		((au|ao|ie|ię|ia|ią|ii|iu|io|ió|\bau|\beu|AU|AO|IE|IĘ|IA|IĄ|II|IU|IO|IÓ|\bAU|\bEU)|([aąeęioóuyAĄEĘIOÓUY])){1} 	<< samogłoska lub 'samogłoska złożona'
		((([bcćdfghjklłmńnpqrsśtvwzżźBCĆDFGHJKLŁMŃNPQRSŚTVWZŻŹ])(?=[cjkłmnrstCJKŁMNRST]))?)		<< potem spółgłoska jeśli jest też kolejna ale już bez tej kolejnej
	)
)(
	([bcćdfghjklłmńnpqrsśtvwzżźBCĆDFGHJKLŁMŃNPQRSŚTVWZŻŹ]{0,4})		<< spółgłoski
	(?=([\s\.\-\?_,:;"!]+|$))	<< delimitery lub koniec ale bez nich
)?
`