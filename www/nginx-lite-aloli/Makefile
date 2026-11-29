# lite + HTTP/2, aloli
PKGNAMESUFFIX=	-lite-aloli
COMMENT=	Robust and small WWW server (lite + HTTP/2, aloli)

MASTERDIR=	${PORTSDIR}/www/nginx

# Paquet MAISON : nom distinct de tout paquet officiel (jamais de chevauchement).
CONFLICTS_INSTALL=	nginx nginx-devel nginx-full nginx-lite nginx-lite-aloli-devel \
			nginx-lite-passenger-* nginx-lite-quimeo nginx-naxsi

# Options du nginx-lite OFFICIEL (www/nginx-lite : FILE_AIO HTTP HTTP_CACHE
# HTTP_REALIP HTTP_REWRITE HTTP_SSL PCRE_ONE THREADS) + HEADERS_MORE + HTTPV2 +
# IPV6 ; mêmes options que nginx-lite-quimeo (overlay quimeo).
# HEADERS_MORE : module tiers headers-more, COMPILÉ DANS nginx (sans DSO, donc
# sans `load_module`) : `more_clear_headers Server;` (recette
# nginx-lite-aloli) ne laisse plus voir nginx.
# HTTP_CACHE : proxy_cache (miroirs, caches derrière nginx) ;
# HTTP_REWRITE : return/rewrite du socle nginx-lite (:80 → HTTPS).
OPTIONS_DEFAULT=	FILE_AIO HEADERS_MORE HTTP HTTP_CACHE HTTP_REALIP \
			HTTP_REWRITE HTTP_SSL HTTPV2 IPV6 PCRE_ONE THREADS

.include "${MASTERDIR}/Makefile"
