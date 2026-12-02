FROM alpine:3.24
ARG TARGETPLATFORM
ARG BUILDPLATFORM
RUN echo "I am running on $BUILDPLATFORM, building for $TARGETPLATFORM"

RUN apk add --no-cache ca-certificates

# Disable terraform checkpoints. See: https://developer.hashicorp.com/terraform/cli/commands#upgrade-and-security-bulletin-checks
ENV CHECKPOINT_DISABLE=1

# Install terraform
RUN set -eux; \
    TERRAFORM_VERSION=1.17.3; \
    case "$( uname -m )" in \
        'x86') \
            URL="https://releases.hashicorp.com/terraform/1.17.3/terraform_1.17.3_linux_386.zip"; \
            SHA256=e6d9a9c3a27f064a72c3818af346c0d4f48078b6d985b44e953cc82d535e3570; \
            ;; \
        'x86_64') \
            URL="https://releases.hashicorp.com/terraform/1.17.3/terraform_1.17.3_linux_amd64.zip"; \
            SHA256=c020da3e2b9e6ab1484119034bfe4233aa2b1669fc10e2455edded020ccd0510; \
            ;; \
        'armhf') \
            URL="https://releases.hashicorp.com/terraform/1.17.3/terraform_1.17.3_linux_arm.zip"; \
            SHA256=b15cf5293c9570ceb7522383701060e226280b9536f8b97a1449a70e234c5ac8; \
            ;; \
        'armv7l') \
            URL="https://releases.hashicorp.com/terraform/1.17.3/terraform_1.17.3_linux_arm.zip"; \
            SHA256=b15cf5293c9570ceb7522383701060e226280b9536f8b97a1449a70e234c5ac8; \
            ;; \
        'aarch64') \
            URL="https://releases.hashicorp.com/terraform/1.17.3/terraform_1.17.3_linux_arm64.zip"; \
            SHA256=f776c79bfd8ab9c2ddef36a2a2c27b8b44f9cd0ab56f7e6ce1e39e5884a985db; \
            ;; \
        's390x') \
            URL="https://releases.hashicorp.com/terraform/1.17.3/terraform_1.17.3_linux_s390x.zip"; \
            SHA256=45bbeac13c34881c102b5b68444799994a05d30632e0edccdcdb1c1402bd0369; \
            ;; \
        *) \
            echo "Architecture not supported"; \
            exit 1; \
            ;; \
    esac; \
    FILE=terraform.zip; \
    wget -q "$URL" -O "$FILE"; \
    echo "$SHA256  $FILE" | sha256sum -c -; \
    unzip "$FILE" -d extract; \
    mkdir -pv /usr/local/bin; \
    BIN=$( find extract -type f -name "terraform" | head -n1 ); \
    mv -v "$BIN" /usr/local/bin/terraform; \
    chmod +x /usr/local/bin/terraform; \
    CHECKPOINT_DISABLE=1 terraform version; \
    rm -rf extract; \
    rm -f "$FILE"; \
    :

CMD [ "terraform" ]
