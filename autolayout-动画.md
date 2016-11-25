我们由浅入深开始探讨Autolayout的动画吧。
我们的第一个动画是最最最基本的UIView的animation - 位移。废话少说，直接上硬货：
```objective-c
-(void)setupWidgets{
    [super setupWidgets];
    
    self.viewTopPlaceHolder = QUICK_SUBVIEW(self.viewContentView, UIView);
    self.viewBottomPlaceHolder = QUICK_SUBVIEW(self.viewContentView, UIView);
    
    NSString* layoutTree = @"\
                V:|[_viewTopPlaceHolder(0)]; \
                V:[_viewBottomPlaceHolder(0)]|;\
                H:|[_viewTopPlaceHolder(0)]; \
                H:|[_viewBottomPlaceHolder(0)];";
    
    [self.viewContentView q_addConstraintsByText:layoutTree involvedViews:NSDictionaryOfVariableBindings(_viewTopPlaceHolder, _viewBottomPlaceHolder)];
    
    [self setupBasicAnimations];
    
    [self refreshContent];
}

-(void)setupBasicAnimations{
    UIView* viewPlayground = QUICK_SUBVIEW(self.viewContentView, UIView);
    UILabel* labelText = QUICK_SUBVIEW(viewPlayground, UILabel);
    UIButton* buttonAnimate = QUICK_SUBVIEW(self.viewContentView, UIButton);
    UIView* viewDivider = QUICK_SUBVIEW(self.viewContentView, UIView);
    
    NSString* layoutTree = @"\
        V:[_viewTopPlaceHolder]-[viewPlayground];\
        V:[viewPlayground(200)]-20-[buttonAnimate(44)]-[viewDivider(1)] {left, right};\
        V:[viewDivider]-[_viewBottomPlaceHolder]|;\
        H:|[viewPlayground]|;\
        \
            V:[labelText]-(>=0)-|;\
            H:[labelText]-(>=0)-|;\
    ";
    
    [self.viewContentView q_addConstraintsByText:layoutTree
                                   involvedViews:NSDictionaryOfVariableBindings(viewPlayground, labelText, buttonAnimate, viewDivider, _viewTopPlaceHolder, _viewBottomPlaceHolder)];
    NSArray* constraints = [viewPlayground q_addConstraintsByText:@"H:|[labelText]; V:|[labelText];" involvedViews:NSDictionaryOfVariableBindings(labelText)];
    
    viewPlayground.backgroundColor = [UIColor grayColor];
    
    labelText.text = @"Basic Moving Animation";
    labelText.backgroundColor = [UIColor blueColor];
    labelText.textColor = [UIColor whiteColor];
    
    [buttonAnimate setTitle:@"Basic Autolayout Animation" forState:UIControlStateNormal];
    [buttonAnimate setBackgroundColor:[UIColor greenColor]];
    [buttonAnimate q_addTapAction:^(UIButton *sender) {
        
        NSLayoutConstraint* xConstraint = constraints[0];
        NSLayoutConstraint* yConstraint = constraints[1];
        
        [viewPlayground layoutIfNeeded];
        [UIView animateWithDuration:0.6 animations:^{
            xConstraint.constant = rand() % 300;
            yConstraint.constant = rand() % 200;
            [viewPlayground layoutIfNeeded];
        }];
    }];
    
    viewDivider.backgroundColor = [UIColor blackColor];
    
    self.viewTopPlaceHolder = viewDivider;
}
```
想要实现的效果很简单，就是在动画区域内，在按钮点下去之后，过一个位移。效果可以通过下载demo的代码观看。由于要重点突出做动画的内容，所以画面有点糙，请别介意。
位移是做出来了，但细细看一下，其实效果并不好。主要体现在，控件的origin虽然是动画渐变的，但是，控件的大小并没有大小的动画。比如，如果控件比较靠边边，会挤压它变形。但这个变形在动画开始的那一刻就已经做完了。所以看到的动画只是位移的动画。很生硬。
所以，效果不是很好哇。我们继续走，看能不能通过别的方式改善动画的质量。
