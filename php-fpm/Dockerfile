FROM php:8.3-fpm

# PHP 확장(calendar, bcmath) 병렬 빌드 설치
RUN docker-php-ext-install -j$(nproc) calendar bcmath

# OOPS-ORG 음력 라이브러리(Lunar, KASI-Lunar, myException) 설치 후 불필요한 git 제거
RUN apt-get update && apt-get install -y --no-install-recommends git \
    && mkdir -p /usr/share/pear \
    && git clone --depth 1 https://github.com/OOPS-ORG-PHP/myException.git /tmp/myException \
    && cp /tmp/myException/myException.php /usr/share/pear/ \
    && git clone --depth 1 https://github.com/OOPS-ORG-PHP/Lunar.git /tmp/Lunar \
    && cp -r /tmp/Lunar/Lunar.php /tmp/Lunar/Lunar /usr/share/pear/ \
    && git clone --depth 1 https://github.com/OOPS-ORG-PHP/KASI-Lunar.git /tmp/KASI-Lunar \
    && cp -r /tmp/KASI-Lunar/KASI_Lunar.php /tmp/KASI-Lunar/KASI_Lunar /tmp/KASI-Lunar/data /tmp/KASI-Lunar/KASI-data.txt /usr/share/pear/ \
    && rm -rf /tmp/myException /tmp/Lunar /tmp/KASI-Lunar \
    && apt-get purge -y --auto-remove git \
    && rm -rf /var/lib/apt/lists/*

# PHP include_path에 /usr/share/pear 등록
RUN echo 'include_path = ".:/usr/share/pear:/usr/local/lib/php"' > /usr/local/etc/php/conf.d/pear.ini

WORKDIR /var/www/html

# 초기 배포용 소스 복사
COPY html/ /bootstrap-html/

# 엔트리포인트 스크립트 복사 및 실행 권한 부여 (CRLF 방어 포함)
COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN sed -i 's/\r$//' /usr/local/bin/entrypoint.sh && chmod +x /usr/local/bin/entrypoint.sh

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]

EXPOSE 9000
CMD ["php-fpm"]
