# lite + HTTP/2, aloli — canal -devel.
#
# Destiné au SERVEUR DE TEST : valider un changement du paquet avant les
# serveurs de production. Promu ensuite en nginx-lite-aloli (Makefile recopié,
# sauf l'en-tête, le nom du paquet, le commentaire et CONFLICTS_INSTALL).
PKGNAMESUFFIX=	-lite-aloli-devel
COMMENT=	Robust and small WWW server (lite + HTTP/2, aloli, development)

MASTERDIR=	${PORTSDIR}/www/nginx

# Paquet MAISON : nom distinct de tout paquet officiel (jamais de chevauchement).
CONFLICTS_INSTALL=	nginx nginx-devel nginx-full nginx-lite nginx-lite-aloli \
			nginx-lite-passenger-* nginx-lite-quimeo nginx-naxsi

# Options du nginx-lite OFFICIEL (www/nginx-lite : FILE_AIO HTTP HTTP_CACHE
# HTTP_REALIP HTTP_REWRITE HTTP_SSL PCRE_ONE THREADS) + HEADERS_MORE + HTTPV2 +
# IPV6 ; mêmes options que nginx-lite-quimeo (overlay quimeo).
# HEADERS_MORE : module tiers headers-more, COMPILÉ DANS nginx (sans DSO, donc
# sans `load_module`) : `more_clear_headers Server;` (recette
# nginx-lite-aloli-devel) ne laisse plus voir nginx.
# HTTP_CACHE : proxy_cache (miroirs, caches derrière nginx) ;
# HTTP_REWRITE : return/rewrite du socle nginx-lite (:80 → HTTPS).
OPTIONS_DEFAULT=	FILE_AIO HEADERS_MORE HTTP HTTP_CACHE HTTP_REALIP \
			HTTP_REWRITE HTTP_SSL HTTPV2 IPV6 PCRE_ONE THREADS

.include "${MASTERDIR}/Makefile"
