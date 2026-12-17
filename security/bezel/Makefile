PORTNAME=	bezel
CATEGORIES=	security
DIST_SUBDIR=	aloli-crystal

MAINTAINER=	philippe@aloli.fr
COMMENT=	ACME client that obtains, renews and deploys TLS certificates
WWW=		https://github.com/aloli-crystal/bezel

LICENSE=	MIT
LICENSE_FILE=	${WRKSRC}/LICENSE

BUILD_DEPENDS=	crystal:lang/crystal
# Bibliothèques liées (ligne d'édition de liens de crystal build pour
# FreeBSD) ; OpenSSL et zlib : système de base.
LIB_DEPENDS=	libgc-threaded.so:devel/boehm-gc-threaded \
		libpcre2-8.so:devel/pcre2 \
		libyaml.so:textproc/libyaml
# Coffre des identifiants DNS et EAB (/usr/local/bin/age).
RUN_DEPENDS=	age:security/age

USES=		pkgconfig ssl
USE_GITHUB=	yes
GH_ACCOUNT=	aloli-crystal
GH_PROJECT=	bezel

# Sources : archive du projet et de ses shards (Tools/shards-tuples,
# SHARDS_TUPLES_DIST_SUBDIR=aloli-crystal).
.include "${.CURDIR}/Makefile.shards"

# Même utilisateur et même répertoire que security/acme.sh ; les deux
# paquets cohabitent, Bezel n'écrit que dans /var/db/acme/bezel.
USERS=		acme
GROUPS=		acme

SUB_FILES=	500.bezel

PORTEXAMPLES=	dns-hook.sh

OPTIONS_DEFINE=	EXAMPLES

_BEZEL_ENV=	HOME=${WRKDIR} \
		CRYSTAL_CACHE_DIR=${WRKDIR}/crystal-cache

do-build:
	${MKDIR} ${WRKSRC}/bin
	cd ${WRKSRC} && ${SETENV} ${_BEZEL_ENV} crystal build --release --no-debug \
		-o bin/bezel src/cli.cr
	${WRKSRC}/bin/bezel sample > ${WRKSRC}/bezel.toml.sample

do-install:
	${INSTALL_PROGRAM} ${WRKSRC}/bin/bezel ${STAGEDIR}${PREFIX}/bin
	${MKDIR} ${STAGEDIR}${PREFIX}/etc/bezel \
		${STAGEDIR}${PREFIX}/etc/periodic/daily \
		${STAGEDIR}/var/db/acme
	${INSTALL_DATA} ${WRKSRC}/bezel.toml.sample \
		${STAGEDIR}${PREFIX}/etc/bezel/bezel.toml.sample
	${INSTALL_SCRIPT} ${WRKDIR}/500.bezel \
		${STAGEDIR}${PREFIX}/etc/periodic/daily/500.bezel

do-install-EXAMPLES-on:
	${MKDIR} ${STAGEDIR}${EXAMPLESDIR}
	${INSTALL_SCRIPT} ${WRKSRC}/examples/dns-hook.sh ${STAGEDIR}${EXAMPLESDIR}

.include <bsd.port.mk>
