"use client";
import { useState, useRef, useEffect } from 'react';
import { removeBackground } from '@imgly/background-removal';

export default function Home() {
  // Core Image States
  const [imageSrc, setImageSrc] = useState<string | null>(null);
  const [resultSrc, setResultSrc] = useState<string | null>(null);
  const [loading, setLoading] = useState(false);
  const [isDragging, setIsDragging] = useState(false);
  const [sliderPosition, setSliderPosition] = useState(50);

  // Image Scaling & Tooling States
  const [originalWidth, setOriginalWidth] = useState<number>(0);
  const [originalHeight, setOriginalHeight] = useState<number>(0);
  const [scaleWidth, setScaleWidth] = useState<number>(0);
  const [scaleHeight, setScaleHeight] = useState<number>(0);
  const [downloadFormat, setDownloadFormat] = useState<'image/png' | 'image/jpeg'>('image/png');
  const [aspectRatioLocked, setAspectRatioLocked] = useState<boolean>(true);
  
  const fileInputRef = useRef<HTMLInputElement>(null);
  const processedCanvasRef = useRef<HTMLCanvasElement | null>(null);

  const supportedImageExtensions = /\.(jpg|jpeg|png|webp|avif|heic|heif|wps)$/i;

  const isHeicLikeFile = (file: File) => /\.(heic|heif)$/i.test(file.name) || /image\/(heic|heif)/i.test(file.type);

  const convertHeicToPngFile = async (file: File) => {
    const importedHeic2any = await import('heic2any');
    const heic2any = importedHeic2any.default ?? importedHeic2any;
    const converted = await heic2any({ blob: file, toType: 'image/png', quality: 0.9 });
    const convertedBlob = Array.isArray(converted) ? converted[0] : converted;
    return new File([convertedBlob], file.name.replace(/\.(heic|heif)$/i, '.png'), { type: 'image/png' });
  };

  const convertToPngDataUrl = async (source: HTMLImageElement | ImageBitmap) => {
    const canvas = document.createElement('canvas');
    const width = source instanceof HTMLImageElement ? source.naturalWidth : source.width;
    const height = source instanceof HTMLImageElement ? source.naturalHeight : source.height;
    canvas.width = width;
    canvas.height = height;

    const ctx = canvas.getContext('2d');
    if (!ctx) throw new Error('Canvas subsystem initialization failed');
    ctx.drawImage(source, 0, 0, width, height);

    return canvas.toDataURL('image/png');
  };

  const loadImageElement = async (file: File) => {
    const objectUrl = URL.createObjectURL(file);
    const img = new Image();
    img.crossOrigin = 'anonymous';
    img.src = objectUrl;

    await new Promise<void>((resolve, reject) => {
      img.onload = () => resolve();
      img.onerror = () => reject(new Error('Failed to decode image data from the provided file.'));
    });

    URL.revokeObjectURL(objectUrl);
    return img;
  };

  // Pre-warm the browser cache system silently on launch
  useEffect(() => {
    if (typeof window !== 'undefined') {
      removeBackground(new ImageData(1, 1), { model: 'isnet', progress: () => {} }).catch(() => {});
    }
  }, []);

  const processFile = async (file: File) => {
    if (!file.type.startsWith('image/') && !supportedImageExtensions.test(file.name)) {
      alert("Unsupported file format.");
      return;
    }

    setResultSrc(null);
    setLoading(true);

    try {
      let normalizedFile = file;
      if (isHeicLikeFile(file)) {
        normalizedFile = await convertHeicToPngFile(file);
      }

      let imageSrcUrl: string | null = null;
      let img: HTMLImageElement | null = null;
      let bitmap: ImageBitmap | null = null;
      let pngDataUrl: string;
      let width = 0;
      let height = 0;

      try {
        img = await loadImageElement(normalizedFile);
        imageSrcUrl = URL.createObjectURL(normalizedFile);
        setImageSrc(imageSrcUrl);
        pngDataUrl = await convertToPngDataUrl(img);
        width = img.naturalWidth;
        height = img.naturalHeight;
      } catch (initialError) {
        if (typeof window !== 'undefined' && 'createImageBitmap' in window) {
          bitmap = await createImageBitmap(normalizedFile);
          pngDataUrl = await convertToPngDataUrl(bitmap);
          setImageSrc(pngDataUrl);
          width = bitmap.width;
          height = bitmap.height;
        } else {
          throw initialError;
        }
      }

      if (width > 0 && height > 0) {
        setOriginalWidth(width);
        setOriginalHeight(height);
        setScaleWidth(width);
        setScaleHeight(height);
      }

      // AI Engine configuration utilizing stable public UNPKG content library endpoint
      const processedBlob = await removeBackground(pngDataUrl, {
        model: 'isnet',
        publicPath: 'https://unpkg.com/@imgly/background-removal-data@1.5.7/dist/',
        output: { format: 'image/png', quality: 0.9 }
      });

      const processedUrl = URL.createObjectURL(processedBlob);
      setResultSrc(processedUrl);
    } catch (error) {
      console.error("AI engine processing failure:", error);
      alert("Error parsing image. Please try another standard image format.");
    } finally {
      setLoading(false);
    }
  };

  // Dimensional Scaling Handlers
  const handleWidthChange = (val: number) => {
    setScaleWidth(val);
    if (aspectRatioLocked && originalWidth > 0) {
      const calculatedHeight = Math.round((val * originalHeight) / originalWidth);
      setScaleHeight(calculatedHeight);
    }
  };

  const handleHeightChange = (val: number) => {
    setScaleHeight(val);
    if (aspectRatioLocked && originalHeight > 0) {
      const calculatedWidth = Math.round((val * originalWidth) / originalHeight);
      setScaleWidth(calculatedWidth);
    }
  };

  // Processes scaling parameters dynamically on an offscreen canvas for final output download
  const downloadScaledImage = async () => {
    if (!resultSrc) return;

    const img = new Image();
    img.src = resultSrc;
    await new Promise((resolve) => (img.onload = resolve));

    const exportCanvas = document.createElement('canvas');
    exportCanvas.width = scaleWidth || originalWidth;
    exportCanvas.height = scaleHeight || originalHeight;

    const ctx = exportCanvas.getContext('2d');
    if (!ctx) return;

    // If exporting to JPEG, fill the background canvas with white color layer instead of transparent black
    if (downloadFormat === 'image/jpeg') {
      ctx.fillStyle = '#FFFFFF';
      ctx.fillRect(0, 0, exportCanvas.width, exportCanvas.height);
    }

    ctx.drawImage(img, 0, 0, exportCanvas.width, exportCanvas.height);
    
    // Create download link element automatically
    const finalDataUrl = exportCanvas.toDataURL(downloadFormat, 0.9);
    const downloadLink = document.createElement('a');
    downloadLink.href = finalDataUrl;
    downloadLink.download = `background_remover_scaled.${downloadFormat === 'image/png' ? 'png' : 'jpg'}`;
    document.body.appendChild(downloadLink);
    downloadLink.click();
    document.body.removeChild(downloadLink);
  };

  return (
    <div className="min-h-screen bg-[#090d16] text-slate-200 flex flex-col font-sans selection:bg-emerald-500/20">
      
      {/* Top Header */}
      <header className="border-b border-slate-800/60 bg-[#0c1220]/90 backdrop-blur-md sticky top-0 z-50">
        <div className="max-w-6xl mx-auto px-6 h-16 flex items-center justify-between">
          <div className="flex items-center gap-2 font-black text-xl tracking-tight">
            <span className="bg-gradient-to-r from-emerald-400 to-teal-400 text-transparent bg-clip-text">BACKGROUNDREMOVER</span>
            <span className="text-[10px] tracking-widest bg-emerald-950/80 text-emerald-400 font-bold px-2 py-0.5 rounded border border-emerald-800/30">.CO.IN</span>
          </div>
          <div>
            <span className="text-xs font-semibold tracking-wider text-emerald-400 bg-emerald-500/10 px-3 py-1.5 rounded-full border border-emerald-500/20 shadow-sm">
              ● AI Model Scaler Active
            </span>
          </div>
        </div>
      </header>

      {/* Main Workspace Layout */}
      <main className="flex-1 max-w-5xl w-full mx-auto px-4 py-12 flex flex-col lg:flex-row gap-8 items-start justify-center">
        
        {/* Left Side: Upload & Studio Viewport */}
        <div className="flex-1 w-full space-y-6">
          
          <div className="text-left">
            <h1 className="text-3xl font-extrabold tracking-tight text-white mb-2 sm:text-4xl">
              Erase & Scale <span className="bg-gradient-to-r from-emerald-400 via-teal-300 to-cyan-400 text-transparent bg-clip-text">Simultaneously</span>
            </h1>
            <p className="text-slate-400 text-xs sm:text-sm font-medium">
              Erase backgrounds and scale custom pixel layouts instantly in real-time.
            </p>
          </div>

          <div className="w-full bg-[#121824] border border-slate-800/80 rounded-2xl p-5 shadow-2xl shadow-black/80">
            {!imageSrc && (
              <div 
                onDragOver={(e) => { e.preventDefault(); setIsDragging(true); }}
                onDragLeave={() => setIsDragging(false)}
                onDrop={(e) => { e.preventDefault(); setIsDragging(false); const f = e.dataTransfer.files?.[0]; if (f) processFile(f); }}
                onClick={() => fileInputRef.current?.click()}
                className={`border-2 border-dashed rounded-xl p-20 text-center cursor-pointer transition-all duration-300 flex flex-col items-center justify-center ${
                  isDragging ? 'border-emerald-500 bg-emerald-500/5' : 'border-slate-700 bg-slate-900/40 hover:border-emerald-500/40 hover:bg-slate-900/60'
                }`}
              >
                <input type="file" ref={fileInputRef} onChange={(e) => { const f = e.target.files?.[0]; if (f) processFile(f); }} accept="image/*,.heic,.heif" className="hidden" />
                <div className="h-14 w-14 rounded-full bg-slate-900 flex items-center justify-center border border-slate-800 mb-4 shadow-md">
                  <svg className="w-6 h-6 text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M12 4v16m8-8H4" /></svg>
                </div>
                <p className="text-slate-200 font-semibold mb-1">Select file or drag image here</p>
                <p className="text-slate-500 text-xs font-medium">WPS JPG, JPEG, PNG, WEBP, AVIF, HEIC or HEIF</p>
              </div>
            )}

            {imageSrc && (
              <div className="space-y-4">
                <div className="relative w-full aspect-video rounded-xl overflow-hidden border border-slate-800 bg-[#0d121f] flex items-center justify-center select-none shadow-inner">
                  <div className="absolute inset-0 bg-[url('data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxMiIgaGVpZ2h0PSIxMiI+PHJlY3Qgd2lkdGg9IjYiIGhlaWdodD0iNiIgZmlsbD0iIzE0MWEyOCIvPjxyZWN0IHg9IjYiIHk9IjYiIHdpZHRoPSI2IiBoZWlnaHQ9IjYiIGZpbGw9IiMxNDFhMjgiLz48L3N2Zz4=')] opacity-70"></div>
                  <img src={imageSrc} alt="Input Track Preview" className="absolute max-w-full max-h-full object-contain pointer-events-none" />

                  {loading && (
                    <div className="absolute inset-0 bg-[#090d16]/95 backdrop-blur-xs z-20 flex flex-col items-center justify-center gap-4">
                      <div className="h-8 w-8 rounded-full border-[3px] border-emerald-500 border-t-transparent animate-spin"></div>
                      <p className="text-xs font-bold tracking-widest text-emerald-400 uppercase animate-pulse">Running Neural Optimization...</p>
                    </div>
                  )}

                  {resultSrc && !loading && (
                    <div className="absolute inset-0 w-full h-full">
                      <div className="absolute inset-y-0 left-0 right-0 overflow-hidden z-10" style={{ clipPath: `polygon(0 0, ${sliderPosition}% 0, ${sliderPosition}% 100%, 0 100%)` }}>
                        <img src={resultSrc} alt="Processed Target Image" className="absolute inset-0 w-full h-full object-contain pointer-events-none mx-auto" style={{ maxWidth: '100%', maxHeight: '100%' }} />
                      </div>
                      <input type="range" min="0" max="100" value={sliderPosition} onChange={(e) => setSliderPosition(Number(e.target.value))} className="absolute inset-0 w-full h-full opacity-0 cursor-ew-resize z-30" />
                      <div className="absolute inset-y-0 pointer-events-none z-20 w-[2px] bg-gradient-to-b from-emerald-400 to-teal-500" style={{ left: `${sliderPosition}%` }}>
                        <div className="absolute top-1/2 -translate-y-1/2 -translate-x-1/2 h-8 w-8 rounded-full bg-slate-900 border border-slate-700 shadow-2xl flex items-center justify-center text-emerald-400 text-xs font-extrabold">↔</div>
                      </div>
                    </div>
                  )}
                </div>

                <div className="flex items-center justify-start">
                  <button onClick={() => { setImageSrc(null); setResultSrc(null); }} className="px-4 py-2 text-xs font-bold text-slate-400 hover:text-white bg-slate-900 border border-slate-800 rounded-lg transition-colors">
                    ← Reset Workspace
                  </button>
                </div>
              </div>
            )}
          </div>
        </div>

        {/* Right Side: Image Scaling Tools Panel */}
        {imageSrc && (
          <div className="w-full lg:w-80 bg-[#121824] border border-slate-800/80 rounded-2xl p-5 shadow-2xl lg:mt-14">
            <h2 className="text-sm font-bold uppercase tracking-wider text-slate-400 mb-4 border-b border-slate-800 pb-2">Image Scaling Tools</h2>
            
            {/* Resolution Form Settings */}
            <div className="space-y-4">
              <div>
                <label className="block text-xs font-semibold text-slate-400 mb-1.5">Width (Pixels)</label>
                <input 
                  type="number" 
                  value={scaleWidth || ''} 
                  onChange={(e) => handleWidthChange(Number(e.target.value))}
                  className="w-full bg-[#090d16] border border-slate-800 rounded-lg px-3 py-2 text-sm text-white focus:outline-none focus:border-emerald-500/60 font-mono"
                />
              </div>

              <div>
                <label className="block text-xs font-semibold text-slate-400 mb-1.5">Height (Pixels)</label>
                <input 
                  type="number" 
                  value={scaleHeight || ''} 
                  onChange={(e) => handleHeightChange(Number(e.target.value))}
                  className="w-full bg-[#090d16] border border-slate-800 rounded-lg px-3 py-2 text-sm text-white focus:outline-none focus:border-emerald-500/60 font-mono"
                />
              </div>

              {/* Aspect Ratio Lock Toggle switch */}
              <div className="flex items-center justify-between bg-[#090d16] p-2.5 rounded-lg border border-slate-800/60">
                <span className="text-xs font-medium text-slate-400">Lock Aspect Ratio</span>
                <input 
                  type="checkbox" 
                  checked={aspectRatioLocked} 
                  onChange={(e) => setAspectRatioLocked(e.target.checked)}
                  className="h-4 w-4 accent-emerald-400 rounded cursor-pointer"
                />
              </div>

              <div className="pt-2">
                <label className="block text-xs font-semibold text-slate-400 mb-1.5">Output File Extension</label>
                <div className="grid grid-cols-2 gap-2 bg-[#090d16] p-1 rounded-lg border border-slate-800/60">
                  <button 
                    onClick={() => setDownloadFormat('image/png')}
                    className={`py-1.5 text-xs font-bold rounded-md transition-all ${downloadFormat === 'image/png' ? 'bg-slate-800 text-emerald-400 shadow-sm' : 'text-slate-500 hover:text-slate-300'}`}
                  >
                    PNG (Transparent)
                  </button>
                  <button 
                    onClick={() => setDownloadFormat('image/jpeg')}
                    className={`py-1.5 text-xs font-bold rounded-md transition-all ${downloadFormat === 'image/jpeg' ? 'bg-slate-800 text-emerald-400 shadow-sm' : 'text-slate-500 hover:text-slate-300'}`}
                  >
                    JPG (Solid White)
                  </button>
                </div>
              </div>

              <div className="pt-4">
                <button 
                  disabled={!resultSrc || loading}
                  onClick={downloadScaledImage}
                  className={`w-full py-3 text-xs font-bold tracking-wide text-slate-950 bg-gradient-to-r from-emerald-400 to-teal-400 hover:from-emerald-500 hover:to-teal-500 rounded-lg shadow-xl shadow-emerald-500/5 transition-transform active:scale-[0.98] flex items-center justify-center gap-2 ${(!resultSrc || loading) ? 'opacity-40 cursor-not-allowed' : ''}`}
                >
                  Download Output File
                </button>
              </div>

              {/* Metadata Context Display */}
              <div className="text-[10px] text-slate-500 bg-[#090d16]/40 p-2.5 rounded border border-slate-900/80 space-y-1">
                <div className="flex justify-between"><span>Original Layout:</span> <span className="font-mono">{originalWidth}x{originalHeight}px</span></div>
                <div className="flex justify-between"><span>Target Dimension:</span> <span className="font-mono text-emerald-400">{scaleWidth || 0}x{scaleHeight || 0}px</span></div>
              </div>

            </div>
          </div>
        )}
      </main>

      <footer className="border-t border-slate-900 py-6 text-center text-[11px] tracking-wider text-slate-600 bg-[#060910]">
        <p>© 2026 backgroundremover.co.in • Dynamic Neural Transformer Platform Workspace</p>
      </footer>
    </div>
  );
}
