To make ITK 4.11 compile, you have to adapt two small patches. This is probably addressed (at least in part) in the next ITK release (see http://review.source.kitware.com/#/c/22089/).

In src-4.11.0\Modules\Core\GPUCommon\include\itkGPUImage.h, change line 179 from
```
virtual void Graft(const Self *data) ITK_OVERRIDE;
```
to
```
  virtual void Graft(const Self *data);
```
In src-4.11.0\Modules\Core\GPUCommon\include\itkGPUImageToImageFilter.h, change lines 76-77 from
```
  virtual void GraftOutput(typename itk::GPUTraits< TOutputImage >::Type *output) ITK_OVERRIDE;
  virtual void GraftOutput(const DataObjectIdentifierType & key, typename itk::GPUTraits< TOutputImage >::Type *output) ITK_OVERRIDE;
```
to 
```
  virtual void GraftOutput(typename itk::GPUTraits< TOutputImage >::Type *output);
  virtual void GraftOutput(const DataObjectIdentifierType & key, typename itk::GPUTraits< TOutputImage >::Type *output);
```