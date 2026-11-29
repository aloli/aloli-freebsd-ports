# lite + HTTP/2, aloli — canal -devel.
#
# Destiné au SERVEUR DE TEST : valider un changement du paquet avant les
# serveurs de production. Promu ensuite en nginx-lite-aloli (Makefile recopié,
# sauf le nom du paquet, le commentaire et CONFLICTS_INSTALL).
PKGNAMESUFFIX=	-lite-aloli-devel
COMMENT=	Robust and small WWW server (lite + HTTP/2, aloli, development)

MASTERDIR=	${PORTSDIR}/www/nginx

# Paquet MAISON : nom distinct de tout paquet officiel (jamais de chevauchement).
CONFLICTS_INSTALL=	nginx nginx-devel nginx-full nginx-lite nginx-naxsi \
			nginx-lite-aloli

# Options de nginx-lite (HTTP, HTTP_SSL, IPV6, FILE_AIO, THREADS) + HTTPV2 ;
# sans cache proxy ni realip (non utilisés).
# HEADERS_MORE : module tiers headers-more, COMPILÉ DANS nginx (sans DSO, donc
# sans `load_module`) : `more_clear_headers Server;` (recette
# nginx-lite-aloli) ne laisse plus voir nginx.
OPTIONS_DEFAULT=	FILE_AIO HEADERS_MORE HTTP HTTP_CACHE HTTP_REALIP \
			HTTP_REWRITE HTTP_SSL HTTPV2 IPV6 PCRE_ONE THREADS

.include "${MASTERDIR}/Makefile"
