pkgname=(
    gst-plugins-bad
    gst-plugins-bad-libs
)
pkgbase=gst-plugins-bad
pkgver=1.27.2
pkgrel=2
pkgdesc="Multimedia graph framework"
arch=('x86_64')
url="https://gstreamer.freedesktop.org"
license=('LGPL-2.1-or-later')
makedepends=(
    'bzip2'
    'cairo'
    'curl'
    'faad2'
    'gcc-libs'
    'glib2'
    'glib2-devel'
    'glibc'
    'gobject-introspection'
    'gsm'
    "gst-plugins-base=${pkgver}"
    "gstreamer=${pkgver}"
    'imath'
    'json-glib'
    'lcms2'
    'libaom'
    'libass'
    'libdca'
    'libdrm'
    'libfdk-aac'
    'libfreeaptx'
    'libgudev'
    'liblc3'
    'libldac' 
    'libmicrodns'
    'libnice'
    'libusb'
    'libva'
    'libwebp'
    'libx11'
    'libxcb'
    'libxkbcommon'
    'libxkbcommon-x11'
    'libxml2'
    'mesa'
    'meson'
    'nettle'
    'openal'
    'openh264'
    'openjpeg'
    'openssl'
    'opus'
    'orc'
    'pango'
    'python'
    'sbc'
    'shaderc'
    'soundtouch'
    'svt-av1'
    'vulkan-headers'
    'vulkan-loader' 
    'wayland'
    'wayland-protocols'
    'webrtc-audio-processing-1'
    'zlib'
    'zvbi'
)
source=(https://gstreamer.freedesktop.org/src/gst-plugins-bad/${pkgbase}-${pkgver}.tar.xz)
sha256sums=(f4ef4afbc0f71762babed8bba7c2dc4dcd90d5a401e0a79bd05f3b95974976d3)

build() {
    cd ${pkgbase}-${pkgver}

    local meson_args=(
        -D package-name="GStreamer (Flarebird Linux)"
        -D package-origin="https://flarebirdos.github.io"
        -D gpl=enabled
        -D doc=disabled
        -D tests=disabled
        -D aom=enabled
        -D ldac=enabled
        -D openh264=enabled
        -D svtav1=enabled
        -D va=enabled
        -D curl=enabled
        -D curl-ssh2=enabled
        -D faad=enabled
        -D opus=enabled
        -D sbc=enabled
        -D dc1394=disabled
        -D onnx=disabled
        -D opencv=disabled
        -D isac=disabled
        -D webrtcdsp=disabled
        -D webrtc=disabled
        -D assrender=disabled
        -D avtp=disabled
        -D bs2b=disabled
        -D chromaprint=disabled
        -D fluidsynth=disabled
        -D gme=disabled
        -D ladspa=disabled
        -D lv2=disabled
        -D modplug=disabled
        -D mpeg2enc=disabled
        -D mplex=disabled
        -D musepack=disabled
        -D openmpt=disabled
        -D qroverlay=disabled
        -D spandsp=disabled
        -D srt=disabled
        -D teletext=disabled
        -D ttml=disabled
        -D voamrwbenc=disabled
        -D wildmidi=disabled
        -D zbar=disabled
        -D zxing=disabled
        -D aja=disabled
        -D androidmedia=disabled
        -D amfcodec=disabled
        -D cuda-nvmm=disabled
        -D directfb=disabled
        -D directshow=disabled
        -D d3dvideosink=disabled
        -D decklink=disabled
        -D directsound=disabled
        -D fbdev=disabled
        -D flite=disabled
        -D gs=disabled
        -D iqa=disabled
        -D lcevcdecoder=disabled
        -D lcevcencoder=disabled
        -D libde265=disabled
        -D magicleap=disabled
        -D neon=disabled
        -D nvcomp=disabled
        -D nvdswrapper=disabled
        -D openaptx=disabled
        -D openni2=disabled
        -D opensles=disabled
        -D qt6d3d11=disabled
        -D rtmp=disabled
        -D svthevcenc=disabled
        -D svtjpegxs=disabled
        -D tinyalsa=disabled
        -D faac=disabled
        -D voaacenc=disabled
        -D wasapi=disabled
        -D wasapi2=disabled
        -D wpe=disabled
        -D x11=disabled
        -D x265=disabled
    )

    ${meson_options} "${meson_args[@]}"
    ${meson_build}
}

package_gst-plugins-bad() {
    pkgdesc+=" - bad plugins"
    depends=(
        'bzip2'
        'cairo'
        'curl'
        'faad2'
        'gcc-libs'
        'glib2'
        'glibc'
        'gsm'
        "gst-plugins-bad-libs=${pkgver}"
        "gst-plugins-base-libs=${pkgver}"
        "gstreamer=${pkgver}"
        'imath'
        'json-glib'
        'lcms2'
        'libaom'
        'libass'
        'libdca'
        'libfdk-aac'
        'libfreeaptx'
        'libgudev'
        'liblc3'
        'libldac'
        'libmicrodns'
        'libopenmpt'
        'libwebp'
        'libxml2'
        'nettle'
        'openal'
        'openh264'
        'openjpeg2'
        'openssl'
        'opus'
        'orc'
        'pango'
        'sbc'
        'soundtouch'
        'svt-av1'
        'webrtc-audio-processing-1'
        'zvbi'
        'zlib'
    )

    cd ${pkgbase}-${pkgver}
    
    ${meson_install} ${pkgdir}

    _pick gst-plugins-bad-libs ${pkgdir}/usr/include/gstreamer-1.0/gst/audio/{audio-bad-prelude,gstnonstreamaudiodecoder,gstplanaraudioadapter}.h
    _pick gst-plugins-bad-libs ${pkgdir}/usr/include/gstreamer-1.0/gst/{analytics,basecamerabinsrc,codecparsers,cuda,insertbin,interfaces,isoff,mpegts,mse,play,player,sctp,transcoder,uridownloader,va,vulkan,wayland,webrtc}
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/libgst{adaptivedemux,analytics,badaudio,basecamerabinsrc,codecparsers,codecs,cuda,dxva,insertbin,isoff,mpegts,mse}-1.0.so*
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/libgst{photography,play,player,sctp,transcoder,uridownloader,va,vulkan,wayland,webrtc}-1.0.so*
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/pkgconfig/gstreamer-{analytics,bad-audio,codecparsers,cuda,insertbin,mpegts,mse,photography,play,player,sctp,transcoder,vulkan{,-wayland,-xcb},va,wayland,webrtc}-1.0.pc
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/girepository-1.0/{CudaGst,Gst{Analytics,BadAudio,Codecs,Cuda,Dxva,InsertBin,Mpegts,Mse,Play,Player,Transcoder,Va,Vulkan{,Wayland,XCB},WebRTC}}-1.0.typelib
    _pick gst-plugins-bad-libs ${pkgdir}/usr/share/gir-1.0/{CudaGst,Gst{Analytics,BadAudio,Codecs,Cuda,Dxva,InsertBin,Mpegts,Mse,Play,Player,Transcoder,Va,Vulkan{,Wayland,XCB},WebRTC}}-1.0.gir

    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/pkgconfig/gstreamer-plugins-bad-1.0.pc
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaccurip.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstadpcmdec.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstadpcmenc.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaiff.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudiobuffersplit.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudiofxbad.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudiolatency.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudiomixmatrix.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudiovisualizers.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstautoconvert.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstcoloreffects.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstdebugutilsbad.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstdvb.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstdvbsubenc.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstdvbsuboverlay.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstdvdspu.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstfreeverb.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstgaudieffects.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstgdp.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstgeometrictransform.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstid3tag.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstinsertbin.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstinter.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstinterlace.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstivfparse.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstivtc.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstjp2kdecimator.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstjpegformat.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstkms.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstlegacyrawparse.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstmidi.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstmpegpsdemux.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstmpegpsmux.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstmpegtsdemux.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstmpegtsmux.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstmse.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstmxf.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstnetsim.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstnvcodec.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstpcapparse.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstpnm.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstproxy.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstremovesilence.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstrfbsrc.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstrist.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstrtmp2.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstrtpmanagerbad.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstrtponvif.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstsdpelem.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstsegmentclip.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstshm.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstsiren.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstsmooth.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstspeed.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstsubenc.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstswitchbin.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgsttensordecoders.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgsttranscode.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstunixfd.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstuvcgadget.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstuvch264.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstv4l2codecs.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvideofiltersbad.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvideoframe_audiolevel.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvideoparsersbad.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvideosignal.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvmnc.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvulkan.so
    _pick gst-plugins-bad-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstwaylandsink.so

    _pick gst-plugins-bad-libs ${pkgdir}/usr/share/gstreamer-1.0/encoding-profiles
    _pick gst-plugins-bad-libs ${pkgdir}/usr/share/gstreamer-1.0/presets/GstFreeverb.prs
    _pick gst-plugins-bad-libs ${pkgdir}/usr/share/locale/*/LC_MESSAGES/gst-plugins-bad-1.0.mo
    _pick gst-plugins-bad-libs ${pkgdir}/usr/bin/gst-transcoder-1.0
}

package_gst-plugins-bad-libs() {
    pkgdesc+=" - bad libraries"
    depends=(
        'gcc-libs'
        'glib2'
        'glibc'
        "gst-plugins-base-libs=${pkgver}"
        "gstreamer=${pkgver}"
        'libdrm'
        'libglvnd'
        'libgudev'
        'libnice'
        'libusb'
        'libva'
        'libx11'
        'libxcb'
        'libxkbcommon'
        'libxkbcommon-x11'
        'mesa'
        'orc'
        'vulkan-loader'
        'wayland'
        'zlib'
    )

    mv ${pkgname}/* ${pkgdir}
}
