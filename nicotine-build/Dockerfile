FROM msys2

# Install the UCRT64 Python runtime.
RUN msys2 -c 'pacman -Sy --noconfirm --needed mingw-w64-ucrt-x86_64-python'

# Reuse Nicotine+'s own dependency installer and version pins.
COPY --from=nicotine-plus /build-aux/windows/dependencies.py /tmp/dependencies.py

RUN msys2 -c '\
    cd /z/tmp && \
    python dependencies.py && \
    python -c "import sys, cx_Freeze; print(sys.version); print(cx_Freeze.__version__)" \
'
